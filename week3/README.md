# 第三周：Spring Cloud Alibaba + Nacos 学习笔记

> **学习主题：**
> 微服务注册发现、服务间调用、负载均衡、配置中心与服务治理
> **核心技术：** Spring Cloud、Spring Cloud
> Alibaba、Nacos、OpenFeign、Spring Cloud LoadBalancer

---

## 一、本周学习目标

前两周主要学习了 Nginx、Linux 和 Java
服务部署。本周开始进入微服务架构，重点解决以下问题：

1. 微服务拆分后，服务之间如何找到彼此？
2. 服务 IP 和端口发生变化，如何避免修改调用方代码？
3. 一个服务部署多个实例，如何实现负载均衡？
4. 多个微服务的配置如何统一管理？
5. 修改配置后，如何不重新打包就让配置动态生效？
6. 服务实例宕机后，消费者如何感知并切换？
7. Nacos 不可用或服务调用失败时，如何定位问题？

本周需要掌握的完整链路：

```text
Spring Boot 服务启动
        |
        v
读取 Nacos Config 配置
        |
        v
Nacos Discovery 注册服务
        |
        v
消费者发现目标服务
        |
        v
OpenFeign 发起调用
        |
        v
LoadBalancer 选择实例
        |
        v
HTTP 请求到达目标服务
        |
        v
返回业务结果
```

---

# 二、第一课：为什么需要注册中心？

## 2.1 单体服务架构

在单体应用中，通常只有一个 Spring Boot 服务。例如：

```text
服务器：10.0.0.20
端口：8080
服务：edu-service
```

访问地址：

```text
http://10.0.0.20:8080/user/list
```

如果前面使用 Nginx，架构通常是：

```text
客户端
   |
   v
Nginx
   |
   v
Spring Boot
   |
   v
MySQL / Redis
```

这种架构中，服务部署地址相对固定，通常可以直接通过 IP 和端口访问。

## 2.2 微服务拆分后产生的问题

假设系统拆分成：

服务             职责

---

user-service     用户管理
order-service    订单管理
course-service   课程管理
file-service     文件管理

订单服务需要调用用户服务，最原始的方式是直接写死 IP：

```java
String url = "http://10.0.0.11:8081/user/detail/100";
```

这种方式存在几个问题：

### 问题一：IP 变化

用户服务更换服务器：

```text
原来：10.0.0.11:8081
现在：10.0.0.15:8081
```

调用方需要修改配置。

### 问题二：服务多实例

为了提高并发能力，用户服务部署三个实例：

```text
10.0.0.11:8081
10.0.0.12:8081
10.0.0.13:8081
```

订单服务不知道应该调用哪个实例。

### 问题三：服务故障

其中一个实例宕机，订单服务可能还在请求原来的地址。

### 问题四：配置维护困难

随着微服务数量增加，每个服务都需要维护其他服务的 IP
和端口，配置越来越复杂。

## 2.3 Nacos 解决什么问题？

Nacos 是一个服务发现与配置管理平台，主要解决两个问题：

功能             作用

---

服务注册与发现   管理服务实例信息，让服务能够通过名称找到彼此
配置中心         统一管理应用配置，支持配置监听和动态刷新

Nacos 不负责转发业务请求。它主要负责告诉消费者目标服务在哪里。

```text
order-service
      |
      v
向 Nacos 查询 user-service
      |
      v
Nacos 返回实例列表
      |
      v
order-service 选择一个实例
      |
      v
直接向 user-service 发起 HTTP 请求
```

**核心结论：Nacos 是注册中心和配置中心，不是业务请求代理服务器。**

---

# 三、第二课：Nacos 服务注册与发现机制

## 3.1 Nacos Server 和 Nacos Client

需要区分两个概念：

名称           作用

---

Nacos Server   注册中心服务端，维护服务注册信息
Nacos Client   集成在 Spring Boot 项目中的客户端组件

```text
                 Nacos Server
                10.0.0.100:8848
                       |
          +------------+------------+
          |            |            |
          v            v            v
     user-service order-service course-service
       Client        Client        Client
```

每个业务服务通过 Nacos Client 与 Nacos Server 通信。Nacos Client
不是一个需要单独部署的业务服务。

## 3.2 服务注册

假设用户服务：

```text
服务名称：user-service
IP：10.0.0.11
端口：8081
```

启动时，Nacos Client 将自身信息注册到 Nacos。

注册信息包括：

字段          含义

---

serviceName   服务名称
ip            实例 IP
port          实例端口
healthy       健康状态
enabled       是否启用
weight        实例权重
clusterName   集群名称
metadata      自定义元数据
ephemeral     是否临时实例

示例：

```json
{
  "serviceName": "user-service",
  "ip": "10.0.0.11",
  "port": 8081,
  "healthy": true,
  "enabled": true,
  "weight": 1.0,
  "clusterName": "DEFAULT",
  "ephemeral": true
}
```

## 3.3 服务发现

订单服务不需要提前知道用户服务的 IP，只需要通过服务名称查询：

```text
user-service
```

Nacos 返回可用实例信息：

```json
{
  "serviceName": "user-service",
  "instances": [
    {
      "ip": "10.0.0.11",
      "port": 8081
    },
    {
      "ip": "10.0.0.12",
      "port": 8081
    },
    {
      "ip": "10.0.0.13",
      "port": 8081
    }
  ]
}
```

消费者根据实例信息选择目标地址。

## 3.4 服务和服务实例的区别

```text
user-service             一个逻辑服务
    |
    |-- 实例1             10.0.0.11:8081
    |-- 实例2             10.0.0.12:8081
    |-- 实例3             10.0.0.13:8081
```

服务名称是逻辑概念，实例是实际运行的进程及其网络地址。

## 3.5 临时实例与持久实例

### 临时实例 Ephemeral

```yaml
spring:
  cloud:
    nacos:
      discovery:
        ephemeral: true
```

特点：

- 客户端负责维持实例存活状态。
- 异常后可以通过心跳或连接检测感知。
- 实例不健康后可以进一步被自动移除。
- 常见于普通 Spring Cloud 微服务。

### 持久实例 Persistent

```yaml
spring:
  cloud:
    nacos:
      discovery:
        ephemeral: false
```

特点：

- 由服务端主动健康检查。
- 不健康后通常保留实例记录。
- 适合需要长期维护的注册信息。

对比        临时实例               持久实例

---

ephemeral   true                   false
存活维护    客户端                 服务端
健康检查    客户端心跳或连接状态   服务端主动检查
异常处理    超时后可移除           通常保留实例记录
常见用途    普通微服务             需要持久维护的实例

**版本差异：** Nacos 1.x 主要使用定时心跳机制；Nacos 2.x/3.x 的 SDK
客户端主要使用 gRPC 长连接维持实例状态，不能把所有版本都理解为固定间隔的
HTTP 心跳。

## 3.6 服务正常关闭与异常宕机

正常关闭：

```bash
kill 12345
```

默认发送 SIGTERM，JVM 可以执行正常关闭流程。在 Nacos Client
正常完成注销的情况下，注册中心会移除对应实例。

强制关闭：

```bash
kill -9 12345
```

强制结束 JVM，无法执行正常关闭流程。此时：

1. 客户端无法主动注销。
2. Nacos 通过心跳超时或连接异常感知实例失效。
3. 更新实例健康状态。
4. 临时实例可能进一步被移除。

## 3.7 实例健康状态

重点理解四个属性：

属性        含义

---

healthy     当前实例是否健康
enabled     是否允许接收发现流量
weight      实例权重
ephemeral   是否为临时实例

其中：

- `healthy=false`：实例不健康。
- `enabled=false`：实例被管理员禁用。
- `weight`：供支持权重的客户端负载均衡策略使用。
- `ephemeral`：决定实例的生命周期管理方式。

注意：Nacos 保存权重，不代表所有负载均衡组件都会自动按照 Nacos weight
分配流量。

Nacos
还存在保护阈值机制。在保护模式下，服务发现结果可能包含不健康实例，以避免可用实例比例过低时整个服务被认为完全不可用。实际效果需要结合
Nacos 版本和客户端选择逻辑判断。

---

# 四、第三课：OpenFeign 与负载均衡

## 4.1 OpenFeign 是什么？

OpenFeign 是 Spring Cloud 提供的声明式 HTTP 客户端。它允许开发者通过定义
Java 接口的方式发起 HTTP 请求。

传统调用：

```java
String url = "http://10.0.0.11:8081/user/detail/100";

UserDTO user = restTemplate.getForObject(
    url,
    UserDTO.class
);
```

使用 Feign：

```java
UserDTO user = userFeignClient.getUserById(100L);
```

OpenFeign 底层仍然是 HTTP 通信，并不是直接调用另一个服务的 Java 方法。

## 4.2 OpenFeign 的工作原理

定义接口：

```java
@FeignClient(name = "user-service")
public interface UserFeignClient {

    @GetMapping("/user/detail/{id}")
    UserDTO getUserById(
        @PathVariable("id") Long id
    );
}
```

Spring 启动时会创建对应的 Feign 代理对象。

调用：

```java
userFeignClient.getUserById(100L);
```

实际过程：

1. 调用 Feign 代理对象。
2. 解析接口注解。
3. 构建 HTTP 请求。
4. 通过服务发现获取目标实例。
5. 通过负载均衡选择实例。
6. 发起 HTTP 请求。
7. 接收响应并转换成 Java 对象。

## 4.3 三个组件如何配合？

组件                        职责

---

Nacos                       提供服务实例信息
OpenFeign                   声明调用目标服务和接口
Spring Cloud LoadBalancer   选择目标服务实例

完整流程：

```text
order-service
      |
      v
UserFeignClient
      |
      v
OpenFeign
      |
      v
LoadBalancer
      |
      v
Nacos 提供实例列表
      |
      v
选择一个可用实例
      |
      v
HTTP 请求
      |
      v
user-service
```

## 4.4 客户端负载均衡

Spring Cloud LoadBalancer
属于客户端负载均衡，由发起请求的一方选择目标实例。

对比       Nginx              Spring Cloud LoadBalancer

---

类型       代理侧负载均衡     客户端负载均衡
选择位置   Nginx              消费者服务
实例信息   通常通过配置维护   可以从注册中心获取
请求转发   Nginx 代理转发     消费者直接请求目标实例

## 4.5 轮询策略

Spring Cloud LoadBalancer 常见默认策略是 Round Robin 轮询。

```text
第一次请求 -> 实例1
第二次请求 -> 实例2
第三次请求 -> 实例3
第四次请求 -> 实例1
第五次请求 -> 实例2
```

Spring Cloud LoadBalancer 还提供 RandomLoadBalancer 随机策略。

注意：

- 默认轮询不等于按照 Nacos weight 加权轮询。
- 实例列表可能发生变化。
- 并发请求不保证业务处理完成顺序。
- 实例不健康后，需要等待服务发现结果更新。

## 4.6 固定 URL 与服务发现

使用服务发现：

```java
@FeignClient(name = "user-service")
```

指定固定 URL：

```java
@FeignClient(
    name = "user-service",
    url = "http://10.0.0.11:8081"
)
```

方式        结果

---

只写 name   通过服务发现和负载均衡选择实例
指定 url    使用固定地址，不走常规负载均衡

使用 Nacos 服务发现时，通常不要指定固定 URL。

---

# 五、第四课：Nacos 配置中心

## 5.1 为什么需要配置中心？

传统 Spring Boot 项目通常使用：

```text
application.yml
application-dev.yml
application-test.yml
application-prod.yml
```

微服务数量增加后，每个服务都有自己的配置文件。

问题：

1. 配置分散。
2. 修改配置需要更新多个服务。
3. 不同环境容易配置混乱。
4. 配置修改可能需要重新部署。
5. 公共配置难以统一管理。

Nacos Config 负责配置集中管理。

## 5.2 Namespace、Group、Data ID

这是 Nacos 配置中心最重要的三个概念。

概念        作用                           示例

---

Namespace   命名空间，隔离不同资源空间     dev、test、prod
Group       分组，逻辑分类                 DEFAULT_GROUP、COMMON_GROUP
Data ID     配置标识，通常对应配置文件名   order-service.properties

可以理解为：

```text
Namespace
    |
    v
Group
    |
    v
Data ID
    |
    v
配置内容
```

例如：

```text
dev
  |
  |-- DEFAULT_GROUP
  |       |
  |       |-- order-service.properties
  |       |-- user-service.properties
  |
  |-- COMMON_GROUP
          |
          |-- common.properties
```

### Namespace

用于不同环境或租户之间的资源隔离。

默认 Namespace 是 `public`。自定义 Namespace 时，应用配置应使用
Namespace ID，而不是仅使用控制台展示名称。

### Group

用于逻辑分组，默认值：

```text
DEFAULT_GROUP
```

可以按照业务模块、配置用途等方式划分。

### Data ID

对应具体配置文件的标识，例如：

```text
order-service.properties
user-service.properties
common.properties
```

## 5.3 两种配置组织方案

### 方案一：按照环境划分 Namespace

```text
Namespace: dev
  Group: DEFAULT_GROUP
    order-service.properties
    user-service.properties

Namespace: test
  Group: DEFAULT_GROUP
    order-service.properties
    user-service.properties

Namespace: prod
  Group: DEFAULT_GROUP
    order-service.properties
    user-service.properties
```

适合环境隔离要求较高的项目。

### 方案二：按照服务划分 Namespace，环境放到 Group

```text
Namespace: order-service

  Group: dev
    order-service.properties

  Group: test
    order-service.properties

  Group: prod
    order-service.properties
```

这种方式在 Config 配置中心层面是可行的。

但是要注意：Config Namespace 与 Discovery Namespace
是独立配置。如果每个服务单独使用一个 Discovery
Namespace，服务之间可能无法互相发现。

服务发现通常建议：

```text
Discovery Namespace: dev
    |
    |-- user-service
    |-- order-service
    |-- course-service
```

而配置中心可以根据实际权限和管理需求采用独立 Namespace。

## 5.4 引入 Nacos Config

Maven 依赖：

```xml
<dependency>
    <groupId>com.alibaba.cloud</groupId>
    <artifactId>spring-cloud-starter-alibaba-nacos-config</artifactId>
</dependency>
```

如果同时需要服务发现：

```xml
<dependency>
    <groupId>com.alibaba.cloud</groupId>
    <artifactId>spring-cloud-starter-alibaba-nacos-discovery</artifactId>
</dependency>
```

项目应通过兼容的 Spring Boot、Spring Cloud、Spring Cloud Alibaba BOM
统一管理依赖版本。

## 5.5 配置 Nacos Config

较新的 Spring Cloud Alibaba 版本推荐使用 `spring.config.import`
导入远程配置。

示例：

```yaml
spring:
  application:
    name: order-service

  cloud:
    nacos:
      config:
        server-addr: 127.0.0.1:8848
        namespace: YOUR_CONFIG_NAMESPACE_ID
        group: DEFAULT_GROUP

  config:
    import:
      - "optional:nacos:order-service.properties?group=DEFAULT_GROUP&refreshEnabled=true"
```

配置                   含义

---

server-addr            Nacos 服务端地址
namespace              配置中心 Namespace ID
group                  默认配置分组
spring.config.import   导入远程配置
refreshEnabled         是否监听配置变化并支持动态刷新

`optional:`
表示远程配置缺失时允许继续启动。如果配置是服务启动必需的，可以使用非
optional 形式，让配置获取失败时快速暴露问题。

**版本差异：**

- Spring Cloud Alibaba 2023.0.1.3 及以上版本推荐使用
  `spring.config.import`。
- 2025.1.x 开始不再支持通过 Spring Cloud Bootstrap 的 `bootstrap.yml`
  / `bootstrap.properties` 接入 Nacos Config。
- 旧项目需要根据实际版本选择接入方式，不能直接复制新版本配置。

## 5.6 Java 读取 Nacos 配置

### @Value

Nacos 配置：

```properties
order.timeout-ms=3000
order.max-items=20
```

Java：

```java
@RefreshScope
@Component
public class OrderConfig {

    @Value("${order.timeout-ms:3000}")
    private Integer timeoutMs;

    @Value("${order.max-items:20}")
    private Integer maxItems;

    public Integer getTimeoutMs() {
        return timeoutMs;
    }

    public Integer getMaxItems() {
        return maxItems;
    }
}
```

`@Value` 用于读取单个配置。`@RefreshScope` 让 Bean 参与动态刷新机制。

### @ConfigurationProperties

配置：

```properties
order.timeout-ms=3000
order.max-items=20
order.retry-count=3
```

Java：

```java
@Data
@Component
@RefreshScope
@ConfigurationProperties(prefix = "order")
public class OrderProperties {

    private Integer timeoutMs = 3000;

    private Integer maxItems = 20;

    private Integer retryCount = 3;
}
```

读取：

```java
orderProperties.getTimeoutMs();
orderProperties.getMaxItems();
orderProperties.getRetryCount();
```

两者对比：

对比         @Value         @ConfigurationProperties

---

使用方式     单个字段注入   整体对象绑定
适用场景     少量配置       多个关联配置
类型转换     支持           支持
结构化管理   一般           更好

建议：简单配置使用 `@Value`，一组关联配置使用
`@ConfigurationProperties`。

## 5.7 配置动态刷新

假设原始配置：

```properties
order.timeout-ms=3000
```

修改为：

```properties
order.timeout-ms=5000
```

发布后，支持刷新的 Bean 可以读取新值，不需要重新打包 JAR。

流程：

```text
Nacos 控制台发布配置
        |
        v
Nacos Server 保存配置
        |
        v
Nacos Client 感知配置变化
        |
        v
Spring Environment 更新
        |
        v
Spring Refresh 机制
        |
        v
业务 Bean 获取新配置
```

动态刷新需要关注：

1. Data ID 是否正确。
2. Group 是否正确。
3. Namespace 是否正确。
4. 是否启用 refreshEnabled。
5. Bean 是否支持刷新。
6. 业务代码是否缓存了旧值。

并不是所有配置都能动态生效：

配置           是否适合动态刷新

---

业务开关       适合
订单超时时间   适合
重试次数       适合
日志级别       需要日志系统支持
数据库连接池   需要重新配置连接池
server.port    通常需要重启
JVM 参数       必须重启

注意：配置值刷新成功，不代表已经初始化的第三方组件一定会自动重新创建。

---

# 六、第五课：Nacos 服务治理与故障排查

## 6.1 healthy 与 enabled 的区别

属性      含义

---

healthy   实例是否健康
enabled   是否允许消费者选择

例如：

```text
实例1：
healthy=true
enabled=true
```

可以正常参与服务发现。

```text
实例2：
healthy=true
enabled=false
```

实例本身健康，但被管理员禁用。

```text
实例3：
healthy=false
enabled=true
```

实例不健康，通常不会被正常选择。

实际发现结果还会受到集群过滤、保护阈值等因素影响。

## 6.2 weight 权重

例如：

```text
实例1：weight=1
实例2：weight=3
```

支持权重选择的客户端策略可以让实例 2 获得更多请求。

但是 Nacos 保存权重，不代表 Spring Cloud LoadBalancer
默认轮询策略会自动按照 Nacos weight 分配流量。

## 6.3 服务注册成功但找不到实例

错误：

```text
No instances available for user-service
```

含义：消费者没有找到可供当前负载均衡选择的实例。

排查：

1. 服务是否注册成功。
2. 服务名称是否正确。
3. Namespace ID 是否一致。
4. Group 是否一致。
5. healthy 是否正常。
6. enabled 是否启用。
7. 是否存在集群过滤或保护阈值影响。
8. 消费者是否正确集成 Nacos Discovery 和 LoadBalancer。

## 6.4 服务注册成功但 Connection refused

可能原因：

- 注册 IP 错误。
- 端口没有监听。
- 防火墙阻断。
- 云服务器安全组未开放。
- 服务所在服务器网络不可达。

检查服务端口：

```bash
ss -lntp | grep 8081
```

从消费者服务器测试：

```bash
curl http://10.0.0.11:8081/user/detail/100
```

**Nacos 中存在实例，不代表消费者一定能够访问该实例。**

## 6.5 服务注册 IP 错误

例如：

```text
user-service 实际运行：
10.0.0.11:8081
```

但是注册到 Nacos：

```text
127.0.0.1:8081
```

订单服务获取实例后，会访问自己的本机回环地址，而不是用户服务所在机器。

这种情况在多网卡、Docker、Kubernetes 环境中尤其容易发生。

可以根据实际网络环境检查或指定：

```yaml
spring:
  cloud:
    nacos:
      discovery:
        ip: 10.0.0.11
```

是否需要指定 IP，应根据部署环境判断。

## 6.6 Nacos 宕机后的影响

Nacos 不负责转发业务请求。因此，Nacos
宕机不意味着所有已经运行的微服务立即不可用。

场景               可能影响

---

已有服务互相调用   消费者可能继续使用本地实例信息
新服务启动         注册可能失败
新增实例           消费者可能无法及时发现
服务下线           消费者可能暂时保留旧实例
配置读取           新配置可能无法获取
动态配置更新       无法正常接收配置变化

注意：本地缓存不保证无限期有效，具体取决于客户端版本、缓存机制和故障恢复配置。

生产环境建议：

- Nacos 集群部署。
- 监控 Nacos Server。
- 保留必要的本地启动配置。
- 配置合理的超时和降级机制。
- 做好注册中心故障恢复。

## 6.7 Nacos 2.x / 3.x 端口

常见端口：

端口   用途

---

8848   Nacos 主服务/API
9848   客户端 gRPC 通信
9849   服务端之间的 gRPC 通信
7848   集群 Raft 通信

Nacos 3.x 默认控制台端口通常为 8080，Nacos 2.x
控制台通常通过主服务端口访问，具体以实际部署配置为准。

检查端口：

```bash
ss -lntp | grep -E '8848|9848|9849|7848'
```

如果只开放 8848，而没有开放客户端需要的
9848，可能出现控制台可以访问、客户端 gRPC 通信失败的问题。

端口开放应结合单机、集群和实际网络拓扑决定，不要将集群内部端口直接暴露到公网。

---

# 七、第六课：完整微服务实战

## 7.1 项目架构

模拟教育系统：

```text
edu-system/
│
├── edu-common/
│   └── DTO
│
├── user-service/
│   ├── controller/
│   │   └── UserController.java
│   └── UserApplication.java
│
└── order-service/
    ├── controller/
    │   └── OrderController.java
    ├── client/
    │   └── UserFeignClient.java
    ├── service/
    │   └── OrderServiceImpl.java
    └── OrderApplication.java
```

服务              端口 职责

---

user-service      8081 用户管理
order-service     8082 订单管理

## 7.2 Maven 依赖

两个服务需要 Nacos Discovery：

```xml
<dependency>
    <groupId>com.alibaba.cloud</groupId>
    <artifactId>spring-cloud-starter-alibaba-nacos-discovery</artifactId>
</dependency>
```

order-service 还需要：

```xml
<!-- OpenFeign -->
<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-openfeign</artifactId>
</dependency>

<!-- LoadBalancer -->
<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-loadbalancer</artifactId>
</dependency>

<!-- Nacos Config -->
<dependency>
    <groupId>com.alibaba.cloud</groupId>
    <artifactId>spring-cloud-starter-alibaba-nacos-config</artifactId>
</dependency>
```

版本统一通过 BOM 管理。

## 7.3 user-service 配置

application.yml：

```yaml
server:
  port: 8081

spring:
  application:
    name: user-service

  cloud:
    nacos:
      discovery:
        server-addr: 127.0.0.1:8848
        namespace: YOUR_DEV_NAMESPACE_ID
        group: DEFAULT_GROUP
```

## 7.4 用户服务接口

UserDTO：

```java
@Data
@NoArgsConstructor
@AllArgsConstructor
public class UserDTO {

    private Long id;

    private String username;
}
```

UserController：

```java
@RestController
@RequestMapping("/user")
public class UserController {

    @GetMapping("/detail/{id}")
    public UserDTO getUserById(
            @PathVariable("id") Long id) {

        return new UserDTO(
            id,
            "xiaowa"
        );
    }
}
```

## 7.5 order-service 配置

application.yml：

```yaml
server:
  port: 8082

spring:
  application:
    name: order-service

  cloud:
    nacos:
      discovery:
        server-addr: 127.0.0.1:8848
        namespace: YOUR_DEV_NAMESPACE_ID
        group: DEFAULT_GROUP

      config:
        server-addr: 127.0.0.1:8848
        namespace: YOUR_CONFIG_NAMESPACE_ID
        group: DEFAULT_GROUP

  config:
    import:
      - "optional:nacos:order-service.properties?group=DEFAULT_GROUP&refreshEnabled=true"
```

注意：

- Discovery 和 Config 可以使用不同的 Namespace。
- 两个微服务需要在同一个 Discovery Namespace 和 Group
  中，才能按相同的服务身份进行发现。

## 7.6 开启 Feign

OrderApplication：

```java
@SpringBootApplication
@EnableFeignClients(
    basePackages = "com.example.order.client"
)
public class OrderApplication {

    public static void main(String[] args) {
        SpringApplication.run(
            OrderApplication.class,
            args
        );
    }
}
```

如果使用的版本需要显式开启服务发现，可以根据对应版本的配置要求增加
`@EnableDiscoveryClient`。

## 7.7 定义 Feign 客户端

UserFeignClient：

```java
@FeignClient(
    name = "user-service",
    path = "/user"
)
public interface UserFeignClient {

    @GetMapping("/detail/{id}")
    UserDTO getUserById(
        @PathVariable("id") Long id
    );
}
```

这里的：

```java
@FeignClient(name = "user-service")
```

对应用户服务：

```yaml
spring:
  application:
    name: user-service
```

不需要写用户服务的 IP 和端口。

## 7.8 订单业务调用用户服务

OrderServiceImpl：

```java
@Service
@RequiredArgsConstructor
public class OrderServiceImpl {

    private final UserFeignClient userFeignClient;

    public UserDTO getOrderUser(Long userId) {
        return userFeignClient.getUserById(userId);
    }
}
```

OrderController：

```java
@RestController
@RequestMapping("/order")
@RequiredArgsConstructor
public class OrderController {

    private final OrderServiceImpl orderService;

    @GetMapping("/user/{userId}")
    public UserDTO getOrderUser(
            @PathVariable("userId") Long userId) {

        return orderService.getOrderUser(userId);
    }
}
```

## 7.9 订单服务配置动态刷新

Nacos 配置：

```properties
order.timeout-ms=3000
order.max-items=20
order.retry-count=3
```

Java 配置类：

```java
@Component
@RefreshScope
public class OrderRuntimeConfig {

    @Value("${order.timeout-ms:3000}")
    private Integer timeoutMs;

    public Integer getTimeoutMs() {
        return timeoutMs;
    }
}
```

测试接口：

```java
@RestController
@RequiredArgsConstructor
public class OrderConfigController {

    private final OrderRuntimeConfig orderRuntimeConfig;

    @GetMapping("/order/config")
    public Map<String, Object> getConfig() {
        return Map.of(
            "timeoutMs",
            orderRuntimeConfig.getTimeoutMs()
        );
    }
}
```

修改 Nacos 配置后再次请求：

```http
GET http://127.0.0.1:8082/order/config
```

验证是否读取到新值。

## 7.10 启动顺序

```text
1. 启动 Nacos Server
        |
        v
2. 创建 Namespace 和配置
        |
        v
3. 启动 user-service
        |
        v
4. 检查 user-service 注册状态
        |
        v
5. 启动 order-service
        |
        v
6. 检查 order-service 注册状态
        |
        v
7. 调用订单接口
        |
        v
8. 验证 Feign 服务调用
        |
        v
9. 验证 Nacos 动态配置刷新
```

## 7.11 验证接口

请求：

```http
GET http://127.0.0.1:8082/order/user/100
```

最终响应：

```json
{
  "id": 100,
  "username": "xiaowa"
}
```

调用链：

```text
客户端
   |
   v
order-service
   |
   v
OrderController
   |
   v
OrderServiceImpl
   |
   v
UserFeignClient
   |
   v
OpenFeign
   |
   v
LoadBalancer
   |
   v
Nacos 获取 user-service 实例
   |
   v
user-service
   |
   v
UserController
   |
   v
返回 UserDTO
```

---

# 八、常见问题与排查手册

## 8.1 服务发现失败

错误：

```text
No instances available for user-service
```

排查：

1. Nacos 中是否存在 user-service。
2. 服务名称是否正确。
3. Namespace ID 是否一致。
4. Discovery Group 是否一致。
5. 实例是否健康。
6. 实例是否启用。
7. 是否存在集群过滤或保护阈值影响。
8. 消费者是否正常订阅和获取实例。
9. 是否引入 LoadBalancer 依赖。

## 8.2 连接被拒绝

错误：

```text
Connection refused
```

排查：

```bash
ss -lntp | grep 8081
```

从消费者服务器测试：

```bash
curl http://10.0.0.11:8081/user/detail/100
```

检查 IP、端口、网络、防火墙和安全组。

## 8.3 Feign 返回 404

检查：

- Feign 的请求路径。
- Controller 的 RequestMapping。
- GetMapping / PostMapping。
- PathVariable 参数名称。
- 公共 path 是否重复。

## 8.4 配置没有加载

检查：

- Config Namespace。
- Group。
- Data ID。
- Nacos Server 地址。
- spring.config.import。
- 配置格式。

## 8.5 配置修改不生效

检查：

- refreshEnabled。
- Nacos Client 是否接收到配置变化。
- Spring Environment 是否更新。
- Bean 是否支持动态刷新。
- 是否存在 static final 常量。
- 业务代码是否保存了旧值。
- 第三方组件是否需要重新初始化。

## 8.6 Feign 无法注入

检查：

```java
@EnableFeignClients(
    basePackages = "com.example.order.client"
)
```

确保 Feign 接口在扫描范围内。

## 8.7 Nacos 控制台正常，但客户端通信失败

检查：

- Nacos 版本。
- 9848 gRPC 端口。
- Docker 端口映射。
- 防火墙。
- 安全组。
- Nacos 服务端与客户端版本兼容性。

---

# 九、本周重点知识对比

## 9.1 Nginx 与 Nacos

对比           Nginx              Nacos

---

核心定位       反向代理           服务注册发现、配置中心
是否转发请求   是                 否
实例信息       通常通过配置维护   通过注册发现动态维护
主要场景       外部流量入口       微服务内部服务治理

## 9.2 Nacos Discovery 与 Config

对比        Discovery                      Config

---

作用        服务注册发现                   配置管理
Namespace   Discovery Namespace            Config Namespace
Group       Discovery Group                Config Group
核心内容    服务实例                       配置文件
主要配置    spring.cloud.nacos.discovery   spring.cloud.nacos.config

## 9.3 OpenFeign 与 LoadBalancer

对比               OpenFeign            LoadBalancer

---

核心作用           声明式 HTTP 调用     客户端负载均衡
主要工作           解析接口、构建请求   选择目标实例
是否负责服务注册   否                   否
是否依赖服务发现   服务名调用时需要     需要实例列表

---

# 十、本周易错点

1. Nacos Server 和 Nacos Client 不是同一个东西。
2. Nacos 负责服务发现，不负责转发业务请求。
3. 服务名称和服务实例不是同一个概念。
4. Namespace 和 Group 不是同一个概念。
5. Config Namespace 和 Discovery Namespace 是独立配置。
6. 不同 Namespace 下的服务不能直接按照同一个服务身份互相发现。
7. healthy 和 enabled 的含义不同。
8. Nacos 保存权重，不代表默认 LoadBalancer 会自动按权重分配。
9. 服务注册成功，不代表业务接口一定可以访问。
10. OpenFeign 底层仍然是 HTTP 请求。
11. 指定 Feign 固定 URL 后，不再进行常规的服务发现负载均衡。
12. Nacos 配置修改成功，不代表所有 Java Bean 和第三方组件都会自动更新。
13. Nacos 2.x/3.x 不能只关注 8848，还需要考虑 gRPC 通信端口。
14. Nacos
    宕机不意味着已经运行的微服务立即全部不可用，但本地缓存也不保证无限期有效。

---

# 十一、第三周知识地图

```text
Spring Cloud Alibaba
        |
        v
      Nacos
        |
        +---------------------+
        |                     |
        v                     v
   Discovery                Config
        |                     |
        v                     v
    服务注册                配置集中管理
        |                     |
        v                     v
    服务发现                配置动态刷新
        |                     |
        v                     v
   实例健康管理            Spring Environment
        |                     |
        v                     v
   LoadBalancer            Spring Bean
        |
        v
    OpenFeign
        |
        v
    HTTP 调用
        |
        v
   目标微服务
```

本周最重要的知识链路：

```text
服务启动
   |
   v
Nacos Client 初始化
   |
   v
服务注册
   |
   v
Nacos 保存实例
   |
   v
消费者发现服务
   |
   v
OpenFeign 发起请求
   |
   v
LoadBalancer 选择实例
   |
   v
HTTP 通信
   |
   v
返回业务结果
```

---

# 十二、复习清单

完成第三周后，应该能够独立解释以下问题：

- [ ]  为什么微服务需要注册中心？
- [ ]  Nacos Server 和 Nacos Client 有什么区别？
- [ ]  什么是服务注册和服务发现？
- [ ]  服务和服务实例有什么区别？
- [ ]  临时实例和持久实例有什么区别？
- [ ]  Nacos 如何判断实例是否健康？
- [ ]  healthy 和 enabled 有什么区别？
- [ ]  Namespace、Group、Data ID 分别是什么？
- [ ]  Discovery 和 Config 为什么要分开配置？
- [ ]  OpenFeign 是如何工作的？
- [ ]  LoadBalancer 如何选择实例？
- [ ]  Nacos 和 Nginx 有什么区别？
- [ ]  配置中心如何实现动态刷新？
- [ ]  @Value 和 @ConfigurationProperties 有什么区别？
- [ ]  @RefreshScope 的作用是什么？
- [ ]  服务宕机后消费者如何感知实例变化？
- [ ]  Nacos 宕机后业务服务会发生什么？
- [ ]  No instances available 应该如何排查？
- [ ]  Connection refused 应该如何排查？

---

# 十三、本周学习复盘

本周已经完成六个阶段的学习：

课程     学习内容               状态

---

第一课   注册中心的作用         已完成
第二课   Nacos 注册与健康检查   已完成
第三课   OpenFeign 与负载均衡   已完成
第四课   Nacos 配置中心         已完成
第五课   服务治理与故障排查     已完成
第六课   完整微服务实战         已完成

综合练习复盘：

- Namespace 隔离：已经掌握。
- 服务注册和健康检查：基本掌握。
- Feign 与负载均衡：基本掌握。
- 配置动态刷新：需要进一步加强实际排查能力。
- 服务实例变化：需要继续理解订阅更新和本地实例列表缓存。

本周核心收获：

**从单体 Spring Boot
服务部署，进入微服务之间的注册发现、远程调用和统一配置管理。**

---

# 十四、参考资料

以下优先使用官方文档，后续学习新版本时需要关注兼容性变化。

1. [Spring Cloud Alibaba
   官方文档](https://sca.aliyun.com/docs/2025.x/user-guide/nacos/quick-start/)
2. [Spring Cloud Alibaba Nacos
   进阶指南](https://sca.aliyun.com/docs/2025.x/user-guide/nacos/advanced-guide/)
3. [Nacos 官方文档](https://nacos.io/)
4. [Nacos
   服务实例生命周期](https://nacos.io/en/docs/latest/manual/user/naming/instance-lifecycle/)
5. [Nacos
   健康状态与权重](https://nacos.io/en/docs/latest/manual/user/naming/health-and-metadata/)
6. [Spring Cloud OpenFeign
   官方文档](https://docs.spring.io/spring-cloud-openfeign/reference/spring-cloud-openfeign.html)
7. [Spring Cloud LoadBalancer
   官方文档](https://docs.spring.io/spring-cloud-commons/reference/spring-cloud-commons/loadbalancer.html)

---

> 学习原则：不仅要知道某个组件怎么使用，还要理解它解决什么问题、底层如何工作、出现故障应该如何定位。
>
> 每周持续积累原理、配置、实战和排障知识，逐步形成自己的后端技术知识库。
