# 后端开发进阶学习笔记：第一周与第二周

> 学习主题：Nginx 请求转发、Linux 进程与网络、Spring Boot 部署、systemd
> 服务管理\
> 适用场景：Java / Spring Boot 后端服务部署与线上问题排查\
> 建议保存路径：`backend-learning/README.md` 或
> `backend-learning/week01-week02.md`

------------------------------------------------------------------------

## 目录

-   [一、两周学习目标与整体链路](#一两周学习目标与整体链路)
-   [二、第一周：Nginx 与请求转发](#二第一周nginx-与请求转发)
    -   [1.
        请求从域名到后端服务的完整过程](#1-请求从域名到后端服务的完整过程)
    -   [2. DNS、hosts、IP 和端口](#2-dnshostsip-和端口)
    -   [3. listen 与 server_name](#3-listen-与-server_name)
    -   [4. location 匹配规则](#4-location-匹配规则)
    -   [5. proxy_pass 路径转换](#5-proxy_pass-路径转换)
    -   [6. 反向代理请求头](#6-反向代理请求头)
    -   [7. upstream 负载均衡](#7-upstream-负载均衡)
    -   [8.
        静态资源：root、alias、try_files](#8-静态资源rootaliastry_files)
    -   [9. 常见 HTTP 状态码与排障](#9-常见-http-状态码与排障)
    -   [10. 超时配置](#10-超时配置)
    -   [11.
        上传大小限制：client_max_body_size](#11-上传大小限制client_max_body_size)
    -   [12. Nginx 日志](#12-nginx-日志)
    -   [13. 配置检查与热加载](#13-配置检查与热加载)
    -   [14. Nginx、Gateway、Nacos
        的职责区别](#14-nginxgatewaynacos-的职责区别)
-   [三、第二周：Linux 与 Java
    服务部署](#三第二周linux-与-java-服务部署)
    -   [1. 进程、PID、端口和服务状态](#1-进程pid端口和服务状态)
    -   [2. 常用进程与端口命令](#2-常用进程与端口命令)
    -   [3. 前台启动与 nohup 后台启动](#3-前台启动与-nohup-后台启动)
    -   [4. Linux 输出重定向与日志查看](#4-linux-输出重定向与日志查看)
    -   [5. 停止进程：kill 与 kill -9](#5-停止进程kill-与-kill--9)
    -   [6. Spring Boot 多环境配置](#6-spring-boot-多环境配置)
    -   [7. 配置优先级与命令行参数](#7-配置优先级与命令行参数)
    -   [8. 环境变量与 EnvironmentFile](#8-环境变量与-environmentfile)
    -   [9. 外部配置文件](#9-外部配置文件)
    -   [10. JVM 启动参数](#10-jvm-启动参数)
    -   [11. systemd 服务管理](#11-systemd-服务管理)
    -   [12. systemd 日志与启动失败排查](#12-systemd-日志与启动失败排查)
    -   [13. 127.0.0.1、0.0.0.0
        与跨服务器访问](#13-12700100000-与跨服务器访问)
    -   [14. 防火墙、安全组与网络排查](#14-防火墙安全组与网络排查)
-   [四、完整部署实战：JAR → systemd →
    Nginx](#四完整部署实战jar--systemd--nginx)
-   [五、常见故障排查手册](#五常见故障排查手册)
-   [六、常用命令速查表](#六常用命令速查表)
-   [七、关键概念与易错点](#七关键概念与易错点)
-   [八、复习检查清单](#八复习检查清单)

------------------------------------------------------------------------

# 一、两周学习目标与整体链路

第一周重点解决：**客户端请求如何经过 Nginx，最终到达后端服务？**

第二周重点解决：**后端服务如何在 Linux
服务器上启动、运行、监听端口、管理日志，以及出现问题时如何排查？**

把两周内容合起来，就是一条完整的后端请求链路：

``` text
浏览器 / 客户端
       |
       | 1. DNS 将域名解析为 IP
       v
服务器 A：Nginx（例如 10.0.0.10:80）
       |
       | 2. listen / server_name / location
       | 3. proxy_pass
       v
服务器 B：Spring Boot（例如 10.0.0.20:9000）
       |
       | 4. Controller / Service / DAO
       v
MySQL / Redis / MQ / MinIO 等依赖服务
```

排查线上问题时，不要一上来就修改超时时间，也不要只盯着
Nginx。应该沿着请求链路逐层确认：

1.  域名是否解析到正确 IP？
2.  客户端是否能连接 Nginx 的 IP 和端口？
3.  Nginx 是否命中了正确的 `server` 和 `location`？
4.  `proxy_pass` 指向的上游地址是否正确？
5.  Java 进程是否存在？
6.  Java 是否监听了预期端口和网络地址？
7.  Nginx 所在服务器能否直接访问 Java 上游？
8.  防火墙、安全组和路由是否放行？
9.  Java 日志中是否存在启动异常或业务异常？

------------------------------------------------------------------------

# 二、第一周：Nginx 与请求转发

## 1. 请求从域名到后端服务的完整过程

假设用户访问：

``` text
http://api.test.com/api/user/list
```

典型过程：

``` text
api.test.com
    |
    v
DNS / hosts 解析
    |
    v
得到服务器 IP：10.0.0.10
    |
    v
连接 10.0.0.10:80
    |
    v
Nginx 根据 listen 和 Host 选择 server
    |
    v
根据 URI 匹配 location
    |
    v
根据 proxy_pass 转发
    |
    v
后端 Java 服务处理请求
```

需要区分：

-   **域名**：方便人记忆的主机名称，例如 `api.test.com`。
-   **IP**：网络中定位主机的地址，例如 `10.0.0.10`。
-   **端口**：定位主机上的网络服务，例如 HTTP 的 80、HTTPS 的
    443、Spring Boot 的 9000。
-   **URI**：请求路径，例如 `/api/user/list`。
-   **Host 请求头**：客户端请求中携带的域名信息，Nginx
    可以用它选择虚拟主机。

## 2. DNS、hosts、IP 和端口

### 2.1 DNS 的作用

DNS 负责把域名解析为 IP：

``` text
api.test.com  ->  10.0.0.10
```

常用检查命令：

``` bash
nslookup api.test.com
```

或：

``` bash
getent hosts api.test.com
```

`ping` 可以辅助观察主机是否响应 ICMP，但它不能证明 TCP 的 80、443 或
9000 端口一定可用。

### 2.2 hosts 的作用

hosts 是本机静态域名映射文件。常见位置：

-   Linux：`/etc/hosts`
-   Windows：`C:\Windows\System32\drivers\etc\hosts`

示例：

``` text
10.0.0.20 api.test.com
```

这表示在当前机器上，将 `api.test.com` 解析到 `10.0.0.20`。

注意：

-   hosts 只负责域名到 IP 的映射，不配置端口。
-   hosts 修改通常只影响当前机器。
-   如果域名解析不符合预期，要同时考虑 DNS、hosts 和本机 DNS 缓存。

### 2.3 IP 与端口

例如：

``` text
http://10.0.0.20:9000
```

含义：

-   `10.0.0.20`：目标服务器 IP。
-   `9000`：目标服务器上的 TCP 服务端口。

域名解析正确，不代表端口一定开放；端口能连接，也不代表应用接口一定正常。

## 3. listen 与 server_name

一个基础 Nginx 配置：

``` nginx
server {
    listen 80;
    server_name api.test.com;

    location / {
        proxy_pass http://127.0.0.1:9000;
    }
}
```

### listen

``` nginx
listen 80;
```

表示 Nginx 在本机的 80 端口接收连接。

也可以写：

``` nginx
listen 8080;
listen 443 ssl;
```

### server_name

``` nginx
server_name api.test.com;
```

用于根据请求的 Host 域名匹配虚拟主机。

当多个 `server` 监听相同 IP 和端口时，Nginx 会根据请求的 Host 选择匹配的
`server_name`；没有匹配项时，会使用该监听地址和端口对应的默认 server。

排查时要区分：

-   连接不上 80 端口：优先检查监听、防火墙和网络。
-   能连接 Nginx，但进入了错误站点：检查 `listen`、`server_name` 和默认
    server。

## 4. location 匹配规则

`location` 根据请求 URI 选择处理规则。常见写法：

  写法                          含义
  ----------------------------- ------------------------------
  `location = /login`           精确匹配
  `location /api/`              普通前缀匹配
  `location ^~ /api/file/`      前缀匹配成功后，不再检查正则
  `location ~ \.php$`           区分大小写的正则匹配
  `location ~* \.(jpg\|png)$`   不区分大小写的正则匹配

### 匹配过程（重点）

1.  先检查精确匹配 `=`。如果命中，立即使用。
2.  查找所有前缀 location，记录最长前缀。
3.  如果最长前缀带 `^~`，使用它，不再检查正则。
4.  否则按配置文件中的顺序检查正则 location，使用第一个匹配的正则。
5.  如果没有正则匹配，使用之前记录的最长前缀。

示例：

``` nginx
location = /user/list {
    return 200 "exact";
}

location ^~ /api/file/ {
    return 200 "file";
}

location /api/ {
    return 200 "api";
}

location ~* \.(jpg|png)$ {
    return 200 "image";
}
```

常见理解误区：

-   不是简单地"谁写在前面谁优先"。
-   普通前缀匹配通常先比较长度，最长前缀胜出。
-   正则 location 按配置顺序检查。
-   `^~` 的作用是阻止后续正则匹配，不是表示最长前缀本身优先于精确匹配。

## 5. proxy_pass 路径转换

`proxy_pass` 是反向代理的核心指令。

### 5.1 proxy_pass 带 URI（通常表现为带结尾斜杠）

``` nginx
location /api/ {
    proxy_pass http://127.0.0.1:9000/;
}
```

请求：

``` text
/api/user/list
```

转发到：

``` text
http://127.0.0.1:9000/user/list
```

原因：`proxy_pass` 中的 URI `/` 替换了匹配到的 location 前缀 `/api/`。

### 5.2 proxy_pass 不带 URI

``` nginx
location /api/ {
    proxy_pass http://127.0.0.1:9000;
}
```

请求：

``` text
/api/user/list
```

通常会保留原始 URI，转发到：

``` text
http://127.0.0.1:9000/api/user/list
```

### 5.3 对比记忆

  配置                                   请求 `/api/user/list` 的常见转发结果
  -------------------------------------- --------------------------------------
  `proxy_pass http://127.0.0.1:9000/;`   `/user/list`
  `proxy_pass http://127.0.0.1:9000;`    `/api/user/list`

注意：这是普通前缀 location 场景下的常见规则。涉及正则
location、变量、rewrite 等情况时，`proxy_pass` 的 URI
处理规则会更复杂，不能只用"有没有斜杠"概括所有情况。

### 5.4 实际项目示例

客户端访问：

``` text
http://api.test.com/api/user/detail/100
```

Nginx：

``` nginx
location /api/ {
    proxy_pass http://127.0.0.1:9000/;
}
```

Java 最终收到：

``` text
/user/detail/100
```

如果 Java Controller 实际映射是
`/api/user/detail/100`，那么路径配置就不匹配，可能返回 404。

因此排查接口 404 时，要同时确认：

1.  客户端请求路径。
2.  Nginx location 匹配结果。
3.  proxy_pass 是否替换了 URI 前缀。
4.  Java Controller 的真实映射路径。

## 6. 反向代理请求头

Nginx 作为代理时，建议明确转发常用请求头：

``` nginx
location /api/ {
    proxy_pass http://127.0.0.1:9000/;

    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;
}
```

  请求头                作用
  --------------------- --------------------------------------
  `Host`                将原始访问域名传给后端
  `X-Real-IP`           传递 Nginx 看到的客户端 IP
  `X-Forwarded-For`     记录代理链路中的客户端 IP
  `X-Forwarded-Proto`   告诉后端原始请求使用 HTTP 还是 HTTPS

补充：

-   `$remote_addr` 是当前连接到 Nginx 的对端地址；如果前面还有 CDN
    或其他代理，它不一定就是最终用户 IP。
-   `X-Forwarded-For` 不能无条件信任。后端应根据可信代理配置解析客户端
    IP，避免客户端伪造请求头。
-   Spring Boot 如果需要根据转发头识别原始协议、IP，还需要正确配置对应的
    forwarded headers 处理方式。

## 7. upstream 负载均衡

当后端有多个实例时，可以通过 `upstream` 管理上游服务器：

``` nginx
upstream backend_servers {
    server 10.0.0.21:9000;
    server 10.0.0.22:9000;
    server 10.0.0.23:9000;
}

server {
    listen 80;

    location /api/ {
        proxy_pass http://backend_servers/;
    }
}
```

### 常见负载均衡策略

#### 轮询（默认）

``` nginx
upstream backend_servers {
    server 10.0.0.21:9000;
    server 10.0.0.22:9000;
}
```

请求按顺序分配给可用上游。

#### weight：权重

``` nginx
upstream backend_servers {
    server 10.0.0.21:9000 weight=3;
    server 10.0.0.22:9000 weight=1;
}
```

在可用且符合调度条件时，权重较高的节点会分配到更多请求。

#### least_conn：最少连接

``` nginx
upstream backend_servers {
    least_conn;
    server 10.0.0.21:9000;
    server 10.0.0.22:9000;
}
```

优先选择当前活动连接数较少的节点。

#### ip_hash：基于客户端 IP 的哈希

``` nginx
upstream backend_servers {
    ip_hash;
    server 10.0.0.21:9000;
    server 10.0.0.22:9000;
}
```

同一客户端 IP
在节点列表和配置不变等条件下，通常会映射到同一节点。它不等于真正可靠的分布式
Session 方案；客户端经过 NAT 时，多个用户也可能共享同一个出口 IP。

补充：开源 Nginx 的常规 upstream
配置不等于主动健康检查系统。上游失败处理和主动健康检查能力要结合 Nginx
版本、商业版或额外模块判断。

## 8. 静态资源：root、alias、try_files

### 8.1 root

``` nginx
location /images/ {
    root /data;
}
```

请求：

``` text
/images/a.jpg
```

实际查找：

``` text
/data/images/a.jpg
```

`root` 会把完整 URI 拼接到 root 目录后面。

### 8.2 alias

``` nginx
location /images/ {
    alias /data/images/;
}
```

请求：

``` text
/images/a.jpg
```

实际查找：

``` text
/data/images/a.jpg
```

`alias` 会用配置的目录替换匹配到的 location 前缀。

记忆方式：

-   `root`：在根目录后拼接 URI。
-   `alias`：用 alias 目录替换匹配到的路径前缀。

实际配置时要注意 location 和 alias 路径末尾斜杠的搭配。

### 8.3 try_files

``` nginx
location / {
    root /var/www/html;
    try_files $uri $uri/ /index.html;
}
```

含义：

1.  先检查对应文件 `$uri` 是否存在。
2.  再检查对应目录 `$uri/` 是否存在。
3.  都不存在时，内部转到 `/index.html`。

常见用途：前端单页应用（SPA）刷新子路由时回退到 `index.html`。

注意：`try_files` 的最后一个参数可以是 URI 或命名
location，具体行为要结合实际配置理解。

## 9. 常见 HTTP 状态码与排障

  --------------------------------------------------------------------------------------------------
  状态码                  含义                        常见排查方向
  ----------------------- --------------------------- ----------------------------------------------
  200                     请求成功                    检查返回内容是否符合预期

  301/302                 重定向                      检查跳转地址、HTTP/HTTPS 配置

  400                     请求格式错误                参数、请求头、协议格式

  401                     未认证                      Token、登录态、认证配置

  403                     禁止访问                    权限、访问控制、文件权限

  404                     资源不存在                  URI、location、proxy_pass 路径、后端路由

  413                     请求体过大                  `client_max_body_size`

  500                     服务内部错误                后端异常日志、代码、依赖服务

  502                     网关/代理收到无效上游响应   上游地址、端口、进程、连接拒绝、上游异常退出

  503                     服务暂不可用                服务过载、维护状态、上游不可用

  504                     网关等待上游响应超时        上游处理时间、网络、依赖服务、超时配置
  --------------------------------------------------------------------------------------------------

### 502 的典型原因

-   `proxy_pass` 地址或端口写错。
-   Java 服务没有启动。
-   Java 没有监听目标端口。
-   Java 只监听 `127.0.0.1`，但 Nginx 通过服务器内网 IP 访问。
-   防火墙、安全组或网络策略阻止连接。
-   上游进程异常退出、提前关闭连接或返回无效响应。

502 不是"超时"的同义词。连接被拒绝、上游响应无效等也可能产生 502。

### 504 的典型原因

Nginx
已经尝试连接上游，但等待上游响应超过了相应超时限制。应先检查后端处理过程、数据库查询、外部
HTTP 调用、线程池和网络，而不是直接把超时时间无限调大。

## 10. 超时配置

常见配置：

``` nginx
location /api/ {
    proxy_pass http://127.0.0.1:9000/;

    proxy_connect_timeout 5s;
    proxy_send_timeout 30s;
    proxy_read_timeout 60s;
}
```

  配置                      含义
  ------------------------- --------------------------------------------
  `proxy_connect_timeout`   与上游建立连接的超时时间
  `proxy_send_timeout`      向上游发送请求时，两次写操作之间的超时时间
  `proxy_read_timeout`      从上游读取响应时，两次读操作之间的超时时间

特别注意：

-   `proxy_read_timeout` 不是整个请求从开始到结束的总时长限制。
-   如果后端长时间没有向 Nginx 返回数据，可能触发读取超时。
-   盲目增加超时时间可能掩盖慢 SQL、外部接口卡顿、线程池耗尽等根因。
-   排查时先看 Nginx error
    log、后端日志、数据库和外部依赖耗时，再决定是否调整参数。

## 11. 上传大小限制：client_max_body_size

当上传文件过大时，Nginx 可能返回 413。

配置示例：

``` nginx
http {
    client_max_body_size 100m;
}
```

也可以在 `server` 或 `location` 中设置：

``` nginx
server {
    client_max_body_size 100m;
}
```

需要注意：

-   `client_max_body_size` 控制 Nginx 接受的请求体大小。
-   修改后要执行 `nginx -t` 和 reload。
-   后端框架、网关、对象存储服务也可能有自己的上传大小限制，需要一起检查。
-   不要无条件设置成无限大，要结合业务需求和服务器资源设置合理值。

## 12. Nginx 日志

### 12.1 access_log

访问日志记录请求信息：

``` nginx
access_log /var/log/nginx/access.log;
```

查看：

``` bash
tail -f /var/log/nginx/access.log
```

### 12.2 error_log

错误日志记录 Nginx 处理过程中的错误：

``` nginx
error_log /var/log/nginx/error.log warn;
```

查看：

``` bash
tail -f /var/log/nginx/error.log
```

### 12.3 重点关注的信息

排查代理问题时，重点看：

-   `request`：客户端请求了什么 URI。
-   `status`：Nginx 返回了什么状态码。
-   `upstream_addr`：实际访问了哪个上游地址。
-   `upstream_status`：上游返回的状态。
-   `request_time`：Nginx 处理请求的总耗时。
-   `upstream_response_time`：上游响应耗时。

如果默认日志格式没有记录这些字段，需要在 `log_format` 中显式定义。

## 13. 配置检查与热加载

修改配置后，推荐固定执行：

``` bash
sudo nginx -t
sudo nginx -s reload
```

或者使用 systemd 管理 Nginx：

``` bash
sudo nginx -t
sudo systemctl reload nginx
```

两者含义：

-   `nginx -t`：检查配置语法和引用文件等是否存在明显错误。
-   `reload`：让 Nginx 重新加载配置，通常不需要完全停止服务。

常用命令：

``` bash
sudo systemctl status nginx
sudo systemctl restart nginx
sudo systemctl reload nginx
sudo nginx -T
```

`nginx -T`
可以输出当前加载的完整配置，排查配置文件包含关系时很有用，但输出可能包含敏感信息，不要随意对外分享。

## 14. Nginx、Gateway、Nacos 的职责区别

  --------------------------------------------------------------------------------------------------------
  组件                    主要职责                         典型工作
  ----------------------- -------------------------------- -----------------------------------------------
  Nginx                   Web                              域名、HTTPS、静态资源、反向代理、基础负载均衡
                          服务器、反向代理、入口流量转发   

  API Gateway             应用层 API 网关                  API 路由、鉴权、限流、过滤器、统一请求处理

  Nacos                   服务注册发现与配置管理           服务实例注册、服务发现、配置集中管理
  --------------------------------------------------------------------------------------------------------

理解：

-   Nginx 通常位于较靠近外部流量的入口层。
-   Gateway 通常理解业务服务路由、鉴权和应用级过滤逻辑。
-   Nacos 提供服务注册发现和配置管理能力，本身不是 Nginx，也不是 API
    请求代理的替代品。
-   项目可以组合使用它们，也可以根据规模和架构只使用其中一部分。

------------------------------------------------------------------------

# 三、第二周：Linux 与 Java 服务部署

## 1. 进程、PID、端口和服务状态

这四个概念不能混为一谈：

-   **进程**：操作系统正在运行的程序实例。
-   **PID**：进程 ID，用于标识一个进程。
-   **端口监听**：进程在某个 IP 和端口上等待网络连接。
-   **服务可用**：应用不仅在运行，而且能正确处理请求。

关系示意：

``` text
order-service.jar
       |
       v
Java 进程
PID = 18321
       |
       v
监听 TCP 0.0.0.0:9000
       |
       v
HTTP 接口可以正常响应
```

重要结论：

``` text
进程存在 != 服务启动成功
端口监听 != 接口一定正常
systemd active (running) != 业务接口一定健康
```

需要逐层验证：

1.  `ps`：进程是否存在。
2.  `ss`：端口是否监听、监听在哪个地址。
3.  `curl`：接口能否响应。
4.  日志：应用启动和业务处理是否存在异常。

## 2. 常用进程与端口命令

### 2.1 查看进程

``` bash
ps -ef | grep java
```

按服务名称过滤：

``` bash
ps -ef | grep order-service
```

查看指定 PID 的详细信息：

``` bash
ps -fp 18321
```

也可以使用：

``` bash
pgrep -af order-service
```

注意：`ps -ef | grep xxx` 可能把 grep 自己也显示出来；可以使用
`pgrep -af`，或在 grep 模式中使用 `[o]rder-service` 规避自身匹配。

### 2.2 查看端口

``` bash
ss -lntp
```

查看 9000：

``` bash
sudo ss -lntp | grep ':9000'
```

参数含义：

  参数   含义
  ------ ----------------------------------------
  `-l`   只显示监听中的 socket
  `-n`   数字形式显示地址和端口，不进行名称解析
  `-t`   TCP
  `-u`   UDP
  `-p`   显示关联进程信息（可能需要 sudo）

因此：

``` bash
ss -tulpn
```

也是常见的查看 TCP/UDP 监听端口命令。

### 2.3 查看 Java 环境

``` bash
java -version
which java
```

如果需要确认真实 Java 可执行文件路径：

``` bash
readlink -f "$(which java)"
```

systemd 的 `ExecStart` 建议使用明确的 Java 绝对路径，例如
`/usr/bin/java`，不要依赖不确定的 PATH。

## 3. 前台启动与 nohup 后台启动

### 3.1 前台启动

``` bash
java -jar order-service.jar
```

特点：

-   当前终端直接运行 Java 程序。
-   控制台会显示启动日志。
-   终端被当前进程占用。
-   SSH
    断开时，前台进程可能受到会话结束信号影响，不适合作为稳定的生产服务管理方式。

### 3.2 nohup 后台启动

``` bash
nohup java -jar order-service.jar > app.log 2>&1 &
```

拆解：

  片段              作用
  ----------------- -----------------------------------------------
  `nohup`           忽略挂断信号 SIGHUP，降低终端退出对进程的影响
  `java -jar ...`   启动 Spring Boot JAR
  `>`               重定向标准输出，覆盖目标文件
  `app.log`         日志文件
  `2>&1`            将标准错误重定向到标准输出当前指向的位置
  `&`               放到后台执行

`nohup` 通常与 `&` 一起使用：

-   `nohup` 解决进程受到终端挂断信号影响的问题。
-   `&` 让命令在后台运行。

### 3.3 覆盖与追加

覆盖：

``` bash
> app.log
```

每次启动都会覆盖原文件内容。

追加：

``` bash
>> app.log
```

保留原有内容，把新输出追加到文件末尾。

生产排查时如果希望保留历史日志，通常使用：

``` bash
nohup java -jar order-service.jar >> app.log 2>&1 &
```

### 3.4 获取后台进程 PID

``` bash
nohup java -jar order-service.jar >> app.log 2>&1 &
echo $!
```

`$!` 表示当前 Shell 最近一次后台任务的 PID。

注意：nohup
适合简单后台运行，但它不提供完整的服务生命周期管理、开机自启和可靠的异常重启机制。正式部署通常使用
systemd 或容器编排工具。

## 4. Linux 输出重定向与日志查看

Linux 常见文件描述符：

  编号   名称     含义
  ------ -------- ----------
  0      stdin    标准输入
  1      stdout   标准输出
  2      stderr   标准错误

``` bash
java -jar app.jar > app.log 2>&1
```

执行顺序很重要：

1.  `> app.log`：先把标准输出 1 指向 app.log。
2.  `2>&1`：再把标准错误 2 指向标准输出 1 当前指向的位置。

所以正常输出和错误输出都会进入 `app.log`。

查看日志：

``` bash
# 查看最后 100 行
tail -n 100 app.log

# 实时查看新增日志
tail -f app.log

# 查看最后 200 行并持续跟踪
tail -n 200 -f app.log
```

使用 `tail -f` 时按 `Ctrl + C` 是退出日志查看，不会停止另一个后台运行的
Java 进程。

## 5. 停止进程：kill 与 kill -9

### 5.1 正常终止

``` bash
kill 18321
```

默认发送 `SIGTERM`（15），请求进程正常退出。

Spring Boot
可以在正常关闭过程中执行优雅停机逻辑，但实际效果取决于应用配置、版本和正在处理的请求。

### 5.2 强制终止

``` bash
kill -9 18321
```

发送
`SIGKILL`，内核强制终止进程，进程无法捕获该信号并执行自己的清理逻辑。

因此：

-   优先使用 `kill PID`。
-   等待进程退出，再用 `ps` 或 `ss` 验证。
-   只有正常终止无效且确认需要时，才考虑 `kill -9`。
-   如果服务由 systemd 管理，优先使用
    `systemctl stop`，不要绕过服务管理器直接杀进程。

## 6. Spring Boot 多环境配置

常见项目结构：

``` text
src/main/resources/
├── application.yml
├── application-dev.yml
├── application-test.yml
└── application-prod.yml
```

公共配置：

``` yaml
server:
  port: 8080
```

生产环境配置：

``` yaml
server:
  port: 9000
```

指定生产环境启动：

``` bash
java -jar order-service.jar --spring.profiles.active=prod
```

含义：

-   激活 `prod` Profile。
-   加载公共配置 `application.yml`。
-   加载生产环境配置 `application-prod.yml`。
-   对于相同配置项，Profile 专属配置会覆盖非 Profile 专属配置。

例如最终 `server.port` 为 9000。

## 7. 配置优先级与命令行参数

常见配置来源：

1.  命令行参数，例如 `--server.port=7000`。
2.  操作系统环境变量，例如 `SERVER_PORT=9000`。
3.  Spring Boot 配置文件，例如 `application-prod.yml`。
4.  公共配置文件，例如 `application.yml`。

在这些常见来源中，命令行参数通常优先级最高；环境变量通常高于配置文件；Profile
专属配置通常覆盖公共配置文件中的同名配置。

示例：

``` bash
export SERVER_PORT=9000

java -jar order-service.jar \
  --spring.profiles.active=prod \
  --server.port=7000
```

最终端口为：

``` text
7000
```

注意：Spring Boot
完整配置优先级体系还有系统属性、配置导入、测试属性等其他来源。具体项目应结合
Spring Boot
版本和实际配置来源判断，不要把简化顺序当作所有场景的完整规则。

## 8. 环境变量与 EnvironmentFile

### 8.1 Shell 中设置环境变量

``` bash
export DB_PASSWORD='数据库密码'
```

查看变量是否设置：

``` bash
echo "$DB_PASSWORD"
```

生产环境不要随意把密码输出到终端、日志或截图中。可以只检查变量是否存在：

``` bash
test -n "$DB_PASSWORD" && echo "已设置" || echo "未设置"
```

`export` 设置的变量会传递给当前 Shell
启动的子进程，但通常不会自动永久保存，也不会自动传递给 systemd
管理器启动的服务。

### 8.2 Spring Boot 读取环境变量

配置文件：

``` yaml
spring:
  datasource:
    url: jdbc:mysql://10.0.0.30:3306/order_db
    username: order_user
    password: ${DB_PASSWORD}
```

`${DB_PASSWORD}` 表示从 Spring Environment 中解析名为 `DB_PASSWORD`
的属性，操作系统环境变量可以提供这个属性。

如果变量不存在且没有设置默认值，应用启动时可能报：

``` text
Could not resolve placeholder 'DB_PASSWORD'
```

这通常表示占位符无法解析，不等于已经确认数据库服务器不可用。

### 8.3 systemd 使用 EnvironmentFile

创建环境变量文件：

``` text
/etc/order/order-service.env
```

内容：

``` properties
DB_PASSWORD=实际数据库密码
```

注意：

-   systemd 的 EnvironmentFile 中通常写 `KEY=value`。
-   不要写 `export DB_PASSWORD=...`。
-   文件路径必须与 service 中的 `EnvironmentFile` 完全一致。
-   密码文件应限制权限，避免普通用户读取。

例如：

``` bash
sudo chown root:root /etc/order/order-service.env
sudo chmod 600 /etc/order/order-service.env
```

service 文件中引用：

``` ini
EnvironmentFile=/etc/order/order-service.env
```

systemd 启动服务时会读取该文件，并将变量传给 Java 进程。

如果修改的是 `.service` 文件，需要：

``` bash
sudo systemctl daemon-reload
sudo systemctl restart order-service
```

如果只修改了 `.env` 文件内容，通常直接重启服务即可：

``` bash
sudo systemctl restart order-service
```

## 9. 外部配置文件

把配置文件放在 JAR 外面：

``` text
/opt/order/
├── order-service.jar
└── config/
    └── application-prod.yml
```

优点：

-   修改数据库、Redis、业务参数时，不必重新打包 JAR。
-   不同环境可以使用不同配置文件。
-   JAR 包和部署配置可以分开管理。

Spring Boot 默认配置搜索位置包含当前工作目录下的 `config/`
目录。因此，当 systemd 配置：

``` ini
WorkingDirectory=/opt/order
```

并且文件位于：

``` text
/opt/order/config/application-prod.yml
```

通常可以被自动发现。

也可以显式指定额外配置目录：

``` bash
java -jar order-service.jar \
  --spring.profiles.active=prod \
  --spring.config.additional-location=file:/opt/order/config/
```

注意：

-   `spring.config.additional-location` 是在默认位置之外增加配置位置。
-   `spring.config.location` 会改变默认配置位置集合，使用时要谨慎。
-   修改外部配置后，普通 Spring Boot 应用通常需要重启才能让新配置生效。
-   不需要重新打包 JAR，不代表不需要重启服务。

## 10. JVM 启动参数

示例：

``` bash
java -Xms512m -Xmx1024m -jar order-service.jar
```

  参数          含义
  ------------- ----------------
  `-Xms512m`    JVM 初始堆内存
  `-Xmx1024m`   JVM 最大堆内存
  `-jar`        运行指定 JAR

注意：

-   `-Xms` 和 `-Xmx` 是堆内存设置，不等于 Java 进程的全部内存上限。
-   Java 进程还会使用 Metaspace、线程栈、直接内存、JIT、GC 等本地内存。
-   不能只看 `-Xmx` 就判断服务器一定不会发生内存不足。
-   JVM 参数应根据服务器内存、容器限制和实际负载设置。

## 11. systemd 服务管理

systemd 是现代 Linux
系统常用的服务管理器，可以管理服务启动、停止、重启、开机自启和日志。

### 11.1 创建 service 文件

路径：

``` text
/etc/systemd/system/order-service.service
```

示例：

``` ini
[Unit]
Description=Order Spring Boot Service
After=network.target

[Service]
User=app
WorkingDirectory=/opt/order
EnvironmentFile=/etc/order/order-service.env
ExecStart=/usr/bin/java -Xms512m -Xmx1024m -jar /opt/order/order-service.jar --spring.profiles.active=prod
Restart=on-failure
RestartSec=5

[Install]
WantedBy=multi-user.target
```

逐项解释：

  ----------------------------------------------------------------------------------
  配置                                含义
  ----------------------------------- ----------------------------------------------
  `[Unit]`                            服务描述和依赖关系

  `Description`                       服务说明

  `After=network.target`              排序关系：在 network.target
                                      之后启动，不等于保证远程网络或数据库已经可用

  `[Service]`                         服务运行配置

  `User=app`                          使用 app 用户运行进程

  `WorkingDirectory`                  设置工作目录

  `EnvironmentFile`                   从指定文件加载环境变量

  `ExecStart`                         实际启动命令

  `Restart=on-failure`                异常退出时尝试重启

  `RestartSec=5`                      重启前等待 5 秒

  `[Install]`                         enable 时使用的安装目标

  `WantedBy=multi-user.target`        配合 enable 实现多用户运行级别下的开机启动
  ----------------------------------------------------------------------------------

注意：

-   `User=app` 必须是服务器上存在的用户。
-   `app` 必须有权限读取
    JAR、配置文件；如果应用需要写文件，也要有对应目录的写权限。
-   `ExecStart` 推荐使用 Java 和 JAR 的绝对路径。
-   `After=network.target` 只控制启动顺序，不代表数据库一定可连接。
-   如果确实依赖网络在线状态，可以评估
    `network-online.target`，但它也不能保证数据库应用已经就绪。
-   systemd 的 `Restart=on-failure` 不能替代应用健康检查和依赖服务治理。

### 11.2 systemd 常用命令

``` bash
# 重新加载 service 文件
sudo systemctl daemon-reload

# 启动
sudo systemctl start order-service

# 停止
sudo systemctl stop order-service

# 重启
sudo systemctl restart order-service

# 查看状态
sudo systemctl status order-service

# 设置开机自启
sudo systemctl enable order-service

# 取消开机自启
sudo systemctl disable order-service

# 查看是否已设置开机自启
sudo systemctl is-enabled order-service

# 设置开机自启并立即启动
sudo systemctl enable --now order-service
```

重点区别：

  命令              作用
  ----------------- --------------------------------------------
  `start`           当前立即启动
  `enable`          设置未来开机时自动启动，不保证当前立即启动
  `enable --now`    设置开机自启，并立即启动
  `restart`         当前重启服务
  `daemon-reload`   重新读取 systemd unit 文件，不等于重启应用

如果只修改了 `.service` 文件，执行 `daemon-reload` 后再按需要重启服务。

如果只修改外部 YAML 或 EnvironmentFile，通常不需要
`daemon-reload`，但需要重启应用让配置生效。

### 11.3 systemd 状态

常见状态：

-   `active (running)`：服务进程正在运行。
-   `inactive (dead)`：服务当前未运行。
-   `failed`：服务启动或运行失败。

`active (running)` 不代表接口业务一定正常，还要检查端口和 HTTP 响应。

## 12. systemd 日志与启动失败排查

查看最近 100 行：

``` bash
sudo journalctl -u order-service -n 100 --no-pager
```

实时跟踪：

``` bash
sudo journalctl -u order-service -f
```

查看本次系统启动以来的服务日志：

``` bash
sudo journalctl -b -u order-service -n 100 --no-pager
```

查看 unit 配置：

``` bash
sudo systemctl cat order-service
```

典型错误与排查方向：

  -------------------------------------------------------------------------------------------------------------
  日志                                            可能原因                     检查方向
  ----------------------------------------------- ---------------------------- --------------------------------
  `Could not resolve placeholder 'DB_PASSWORD'`   环境变量未注入或名称不一致   EnvironmentFile
                                                                               路径、变量名、文件格式

  `Port 8080 was already in use`                  端口冲突                     `ss -lntp`、占用进程

  `Unable to access jarfile`                      JAR 路径错误或权限不足       ExecStart、文件权限

  `Permission denied`                             用户权限不足                 User、目录和文件权限

  `Failed to configure a DataSource`              数据源配置缺失或不完整       YAML、Profile、环境变量

  `Communications link failure`                   数据库连接失败               DB
                                                                               地址、端口、网络、防火墙、账号

  `Address already in use`                        监听端口已被占用             `ss -lntp`
  -------------------------------------------------------------------------------------------------------------

排查时先看日志中的第一个根因异常，不要只看最后一行堆栈。

## 13. 127.0.0.1、0.0.0.0 与跨服务器访问

这是部署时非常重要的网络知识。

假设：

``` text
服务器 A：10.0.0.10（Nginx）
服务器 B：10.0.0.20（Java）
```

### 13.1 127.0.0.1

``` yaml
server:
  address: 127.0.0.1
  port: 9000
```

表示 Java 只绑定服务器 B 的回环地址。

服务器 B 本机访问：

``` bash
curl http://127.0.0.1:9000/order/list
```

通常可以连接。

服务器 A 访问：

``` bash
curl http://10.0.0.20:9000/order/list
```

无法连接到这个只监听回环地址的服务。

原因：`127.0.0.1` 永远指向当前机器自身的 loopback 接口。

### 13.2 0.0.0.0

``` yaml
server:
  address: 0.0.0.0
  port: 9000
```

表示在 IPv4 场景下监听本机所有 IPv4 网络接口。

服务器 B 可以通过回环地址访问，服务器 A 也可以尝试通过 `10.0.0.20:9000`
访问。

但能否真正访问成功，还取决于路由、防火墙、安全组和网络策略。

### 13.3 三种绑定方式对比

  绑定地址           含义
  ------------------ ----------------------------
  `127.0.0.1:9000`   只监听本机回环地址
  `0.0.0.0:9000`     监听所有本机 IPv4 网络接口
  `10.0.0.20:9000`   只监听本机指定 IPv4 地址

注意：

-   `0.0.0.0` 是服务端监听时使用的通配地址，不是客户端访问目标地址。
-   客户端应该访问 `10.0.0.20:9000`，而不是 `0.0.0.0:9000`。
-   生产环境不应因为绑定了 `0.0.0.0`
    就向所有来源开放端口，应配合防火墙和安全组限制访问来源。

## 14. 防火墙、安全组与网络排查

即使 Java 监听：

``` text
0.0.0.0:9000
```

其他服务器也不一定能连接。

请求还需要经过：

``` text
服务器 A
   |
   v
网络路由
   |
   v
服务器 B 的网络接口
   |
   v
Linux 防火墙 / 云安全组 / 网络 ACL
   |
   v
Java 9000 端口
```

### 14.1 从调用方直接测试上游

在 Nginx 所在服务器 A 执行：

``` bash
curl -v --connect-timeout 3 http://10.0.0.20:9000/order/list
```

这一步非常重要：先绕过 Nginx，直接测试 Nginx 服务器能否访问 Java。

### 14.2 查看路由

``` bash
ip route get 10.0.0.20
```

查看本机到目标 IP 的路由选择。

### 14.3 查看防火墙

如果使用 firewalld：

``` bash
sudo firewall-cmd --list-all
```

如果使用 UFW：

``` bash
sudo ufw status verbose
```

云服务器还要检查云平台安全组入站规则。

生产环境建议只允许 Nginx 服务器访问 Java 端口，例如：

``` text
协议：TCP
端口：9000
来源：10.0.0.10/32
```

不要为了排查直接关闭所有防火墙，也不要无理由将服务端口开放给
`0.0.0.0/0`。

### 14.4 Connection refused 与 Connection timed out

  ------------------------------------------------------------------------------------------------
  错误                     常见含义                   常见方向
  ------------------------ -------------------------- --------------------------------------------
  `Connection refused`     连接被拒绝                 目标端口没有监听、监听地址不匹配、主动拒绝

  `Connection timed out`   连接在限定时间内没有建立   防火墙丢弃、路由不通、网络策略问题
  ------------------------------------------------------------------------------------------------

这只是排查线索，不是绝对结论。还要结合 `ss`、防火墙规则和网络路径判断。

------------------------------------------------------------------------

# 四、完整部署实战：JAR → systemd → Nginx

本节把两周内容串起来，作为以后部署 Spring Boot 服务的参考流程。

## 1. 环境规划

``` text
服务器 A：
IP：10.0.0.10
服务：Nginx
端口：80

服务器 B：
IP：10.0.0.20
服务：Spring Boot
端口：9000

数据库：
IP：10.0.0.30
端口：3306
```

服务器 B 的目录：

``` text
/opt/order/
├── order-service.jar
└── config/
    └── application-prod.yml
```

环境变量文件：

``` text
/etc/order/order-service.env
```

systemd 文件：

``` text
/etc/systemd/system/order-service.service
```

## 2. 检查部署环境

``` bash
java -version
which java
ls -lh /opt/order/
ls -lh /opt/order/config/
sudo ss -lntp | grep ':9000'
```

确认：

-   Java 版本符合项目要求。
-   JAR 文件存在。
-   外部配置文件存在。
-   9000 端口没有被其他进程占用。
-   服务运行用户有读取文件的权限。

## 3. 检查生产配置

`/opt/order/config/application-prod.yml`：

``` yaml
server:
  address: 0.0.0.0
  port: 9000

spring:
  datasource:
    url: jdbc:mysql://10.0.0.30:3306/order_db
    username: order_user
    password: ${DB_PASSWORD}
```

真实项目还应根据项目依赖配置 Redis、MQ、对象存储等连接信息。

## 4. 准备环境变量

`/etc/order/order-service.env`：

``` properties
DB_PASSWORD=实际数据库密码
```

设置权限：

``` bash
sudo chown root:root /etc/order/order-service.env
sudo chmod 600 /etc/order/order-service.env
```

不要把真实密码提交到 GitHub。建议在 GitHub 仓库中只保留脱敏示例，例如：

``` properties
DB_PASSWORD=CHANGE_ME
```

## 5. 创建 systemd 服务

`/etc/systemd/system/order-service.service`：

``` ini
[Unit]
Description=Order Spring Boot Service
After=network.target

[Service]
User=app
WorkingDirectory=/opt/order
EnvironmentFile=/etc/order/order-service.env
ExecStart=/usr/bin/java -Xms512m -Xmx1024m -jar /opt/order/order-service.jar --spring.profiles.active=prod
Restart=on-failure
RestartSec=5

[Install]
WantedBy=multi-user.target
```

## 6. 启动服务

``` bash
# 重新加载 systemd unit 配置
sudo systemctl daemon-reload

# 设置开机自启并立即启动
sudo systemctl enable --now order-service
```

## 7. 验证 Java 服务

``` bash
# 查看服务状态
sudo systemctl status order-service

# 查看启动日志
sudo journalctl -u order-service -n 100 --no-pager

# 检查监听端口
sudo ss -lntp | grep ':9000'

# 在服务器 B 本机测试
curl -v http://127.0.0.1:9000/order/list
```

如果本机 curl 失败，先排查 Java 启动日志、应用端口和接口路径，不要急着改
Nginx。

## 8. 从 Nginx 服务器测试 Java

登录服务器 A：

``` bash
curl -v --connect-timeout 3 http://10.0.0.20:9000/order/list
```

如果服务器 B 本机正常、服务器 A 不通，重点检查：

-   Java 是否绑定 `127.0.0.1`。
-   Java 是否监听 `0.0.0.0` 或服务器 B 的内网 IP。
-   服务器 B 防火墙。
-   云安全组。
-   两台服务器之间的路由和网络 ACL。

## 9. 配置 Nginx

服务器 A 的 Nginx 配置：

``` nginx
server {
    listen 80;
    server_name api.test.com;

    location /api/ {
        proxy_pass http://10.0.0.20:9000/;

        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;

        proxy_connect_timeout 5s;
        proxy_send_timeout 30s;
        proxy_read_timeout 60s;
    }
}
```

客户端请求：

``` text
http://api.test.com/api/order/list
```

由于 `location /api/` 与 `proxy_pass` 中的 URI `/` 配合，Java
收到的路径是：

``` text
/order/list
```

## 10. 检查并加载 Nginx 配置

``` bash
sudo nginx -t
sudo systemctl reload nginx
```

最终从客户端或服务器 A 测试：

``` bash
curl -v http://10.0.0.10/api/order/list
```

如果返回符合预期的数据，整条链路打通。

------------------------------------------------------------------------

# 五、常见故障排查手册

## 场景 1：Nginx 返回 502，Java 进程不存在

排查：

``` bash
ps -ef | grep order-service
sudo systemctl status order-service
sudo journalctl -u order-service -n 100 --no-pager
```

方向：

-   Java 服务没有启动。
-   JAR 路径错误。
-   配置文件错误。
-   数据库或其他依赖导致启动失败。
-   JVM 参数或权限问题。

处理原则：先定位 Java 为什么没有运行，再处理 Nginx。

## 场景 2：Java 进程存在，但 9000 没有监听

检查：

``` bash
ps -ef | grep order-service
sudo ss -lntp | grep ':9000'
sudo journalctl -u order-service -n 100 --no-pager
```

可能原因：

-   Spring Boot 仍在初始化。
-   应用启动过程中发生异常。
-   实际配置的端口不是 9000。
-   Web 容器没有成功启动。
-   应用不是 Web 服务或没有启用 Web Server。

结论：进程存在不代表 Spring Boot 已经成功启动。

## 场景 3：端口被占用

日志：

``` text
Port 8080 was already in use
```

检查：

``` bash
sudo ss -lntp | grep ':8080'
```

查看占用进程：

``` bash
ps -fp <PID>
```

处理：

-   确认占用端口的服务是谁。
-   如果占用服务应该继续运行，就修改当前应用端口。
-   如果占用服务确实废弃，再通过对应的 systemd 服务正常停止。
-   不要看到端口冲突就直接 `kill -9`。

## 场景 4：数据库配置占位符无法解析

日志：

``` text
Could not resolve placeholder 'DB_PASSWORD'
```

检查：

``` bash
sudo systemctl cat order-service
sudo ls -l /etc/order/order-service.env
```

确认 service 中：

``` ini
EnvironmentFile=/etc/order/order-service.env
```

环境变量文件中：

``` properties
DB_PASSWORD=实际密码
```

检查变量是否存在时，避免直接输出密码。

如果 EnvironmentFile 路径写错，修改 `.service` 后执行：

``` bash
sudo systemctl daemon-reload
sudo systemctl restart order-service
```

如果只修改了 env 文件内容：

``` bash
sudo systemctl restart order-service
```

## 场景 5：Java 本机能访问，Nginx 跨服务器访问失败

检查 Java 监听：

``` bash
sudo ss -lntp | grep ':9000'
```

如果结果：

``` text
127.0.0.1:9000
```

Java 只监听回环地址。

如果需要跨服务器访问，可以考虑配置：

``` yaml
server:
  address: 0.0.0.0
  port: 9000
```

重启服务后，再从 Nginx 所在服务器测试：

``` bash
curl -v --connect-timeout 3 http://10.0.0.20:9000/order/list
```

如果仍然超时，继续检查防火墙、安全组和路由。

## 场景 6：Java 正常监听，但跨服务器 Connection timed out

先确认：

``` bash
sudo ss -lntp | grep ':9000'
```

再在调用方测试：

``` bash
curl -v --connect-timeout 3 http://10.0.0.20:9000/order/list
```

然后检查：

``` bash
ip route get 10.0.0.20
sudo firewall-cmd --list-all
```

如果使用 UFW：

``` bash
sudo ufw status verbose
```

还要检查云平台安全组和网络 ACL。

## 场景 7：服务器重启后服务没有启动

检查是否启用：

``` bash
sudo systemctl is-enabled order-service
```

如果返回 `disabled`：

``` bash
sudo systemctl enable order-service
```

检查当前状态：

``` bash
sudo systemctl status order-service
```

查看本次开机日志：

``` bash
sudo journalctl -b -u order-service -n 100 --no-pager
```

需要立即启动并设置未来开机自启：

``` bash
sudo systemctl enable --now order-service
```

## 场景 8：Nginx 返回 404

重点检查：

1.  客户端请求 URI。
2.  命中的 location。
3.  proxy_pass 是否改变路径。
4.  Java Controller 映射路径。
5.  是否实际访问了正确的服务和环境。

例如：

``` nginx
location /api/ {
    proxy_pass http://127.0.0.1:9000/;
}
```

请求 `/api/order/list` 会转发为 `/order/list`。如果后端只映射
`/api/order/list`，就可能出现 404。

------------------------------------------------------------------------

# 六、常用命令速查表

## Nginx

``` bash
# 检查配置
sudo nginx -t

# 重新加载配置
sudo nginx -s reload

# 查看完整配置
sudo nginx -T

# 查看状态
sudo systemctl status nginx

# 查看访问日志
tail -f /var/log/nginx/access.log

# 查看错误日志
tail -f /var/log/nginx/error.log
```

## Linux 进程与端口

``` bash
# 查看进程
ps -ef | grep java

# 查看指定 PID
ps -fp 18321

# 查看监听端口
sudo ss -lntp

# 检查指定端口
sudo ss -lntp | grep ':9000'

# 正常终止进程
kill 18321

# 强制终止（最后手段）
kill -9 18321
```

## Java 与日志

``` bash
# Java 版本
java -version

# 前台启动
java -jar order-service.jar

# nohup 后台启动
nohup java -jar order-service.jar >> app.log 2>&1 &

# 查看最后 100 行
tail -n 100 app.log

# 实时查看日志
tail -f app.log
```

## systemd

``` bash
# 重新加载 unit 文件
sudo systemctl daemon-reload

# 启动
sudo systemctl start order-service

# 停止
sudo systemctl stop order-service

# 重启
sudo systemctl restart order-service

# 查看状态
sudo systemctl status order-service

# 设置开机自启
sudo systemctl enable order-service

# 取消开机自启
sudo systemctl disable order-service

# 查看是否开机自启
sudo systemctl is-enabled order-service

# 设置自启并立即启动
sudo systemctl enable --now order-service

# 查看最近日志
sudo journalctl -u order-service -n 100 --no-pager

# 实时查看日志
sudo journalctl -u order-service -f

# 查看本次开机日志
sudo journalctl -b -u order-service -n 100 --no-pager

# 查看 unit 文件
sudo systemctl cat order-service
```

## 网络

``` bash
# 测试本机 Java 服务
curl -v http://127.0.0.1:9000/order/list

# 从 Nginx 服务器测试 Java 上游
curl -v --connect-timeout 3 http://10.0.0.20:9000/order/list

# 查看路由
ip route get 10.0.0.20

# 查看域名解析
nslookup api.test.com
getent hosts api.test.com
```

------------------------------------------------------------------------

# 七、关键概念与易错点

1.  **域名解析成功，不代表端口可用。** DNS/hosts 解决域名到 IP
    的映射，端口连接是下一层问题。
2.  **Nginx 的 `listen` 和 Spring Boot 的 `server.port` 不是一回事。**
    前者是 Nginx 监听端口，后者是 Java 应用监听端口。
3.  **`location` 不是简单按书写顺序匹配。** 精确匹配、最长前缀、`^~`
    和正则有明确规则。
4.  **`proxy_pass` 末尾 URI 会影响路径转换。**
    修改斜杠可能改变后端收到的 URI。
5.  **502 不等于后端一定没启动。**
    还可能是地址错误、监听地址不匹配、网络拒绝或上游响应无效。
6.  **504 不等于单纯把超时时间调大就能解决。**
    应先分析上游处理和依赖服务耗时。
7.  **进程存在不代表应用启动成功。** 还要检查端口和接口。
8.  **端口监听不代表其他机器能访问。**
    还要看绑定地址、防火墙、安全组和路由。
9.  **127.0.0.1 是当前机器自己。** Nginx 在 A、Java 在 B 时，A 的
    `127.0.0.1` 不是 B。
10. **0.0.0.0 是监听通配地址。** 客户端访问时应使用服务器真实 IP
    或域名。
11. **`nohup` 和 `systemd` 不是同一层次的管理工具。** nohup
    解决挂断信号问题，systemd 负责服务生命周期管理。
12. **`start` 和 `enable` 不同。** start 立即启动；enable
    设置开机自启；enable --now 两者都做。
13. **修改 service 文件后要 daemon-reload。**
    修改普通外部配置文件通常不需要 daemon-reload，但应用一般需要重启。
14. **systemd 不会自动继承当前 SSH Shell 中 export 的变量。** 应通过
    EnvironmentFile 或 systemd 的 Environment 配置注入。
15. **`active (running)` 不等于接口健康。** 还要用 curl
    或健康检查接口验证。
16. **不要轻易 kill -9。** 优先通过 systemctl 或 SIGTERM 正常停止服务。
17. **不要为了排障直接关闭防火墙。** 应精确检查并放行必要来源和端口。
18. **生产配置与密钥不要提交到公开 GitHub。**
    仓库只保存脱敏模板和说明，真实密码放在安全的环境变量或密钥管理系统中。

------------------------------------------------------------------------

# 八、复习检查清单

建议复习时不看答案，自己解释原理并写出命令。

## 第一周：Nginx

-   [ ] 能解释 DNS、hosts、IP、端口之间的关系。
-   [ ] 能解释 listen 和 server_name 的作用。
-   [ ] 能说出 location 的匹配优先级。
-   [ ] 能判断 `proxy_pass` 带 URI 和不带 URI 时的路径变化。
-   [ ] 能写出常用代理请求头。
-   [ ] 能解释 upstream 的轮询、weight、least_conn、ip_hash。
-   [ ] 能区分 root、alias、try_files。
-   [ ] 能区分 404、413、502、504。
-   [ ] 能解释 connect、send、read timeout。
-   [ ] 能使用 access log 和 error log 排查请求。
-   [ ] 能使用 nginx -t 和 reload 安全加载配置。
-   [ ] 能区分 Nginx、Gateway、Nacos 的职责。

## 第二周：Linux 与 Java 部署

-   [ ] 能使用 ps 查进程和 PID。
-   [ ] 能使用 ss 查端口及监听地址。
-   [ ] 能解释进程存在、端口监听、接口可用的区别。
-   [ ] 能写出 nohup 后台启动命令。
-   [ ] 能解释 `> app.log 2>&1 &`。
-   [ ] 能使用 tail 查看日志。
-   [ ] 能区分 kill 和 kill -9。
-   [ ] 能使用 Spring Profile 指定运行环境。
-   [ ] 能解释命令行参数、环境变量、配置文件的常见优先级。
-   [ ] 能使用 EnvironmentFile 给 systemd 注入环境变量。
-   [ ] 能解释外部配置文件的作用。
-   [ ] 能编写基本的 systemd service 文件。
-   [ ] 能使用 start、stop、restart、status、enable。
-   [ ] 能使用 journalctl 查看服务日志。
-   [ ] 能解释 127.0.0.1 和 0.0.0.0。
-   [ ] 能从调用方使用 curl 测试跨服务器访问。
-   [ ] 能排查端口冲突、防火墙、安全组和路由问题。
-   [ ] 能完成 JAR、systemd、Nginx 的完整部署链路。

## 最终自测：不看笔记完成一次部署

给定：

``` text
Nginx：10.0.0.10:80
Java：10.0.0.20:9000
MySQL：10.0.0.30:3306
```

要求独立完成：

1.  检查 Java 环境、JAR、配置文件和端口。
2.  准备 Spring Boot 生产配置和数据库环境变量。
3.  编写 systemd service。
4.  设置开机自启并启动服务。
5.  检查进程、端口、日志和接口。
6.  从 Nginx 服务器直接 curl Java 上游。
7.  编写 Nginx 反向代理配置。
8.  执行 nginx -t 和 reload。
9.  从客户端访问完整 API。
10. 模拟 502、端口冲突、环境变量缺失和开机自启失败，并独立定位原因。

------------------------------------------------------------------------

## 学习总结

第一周解决的是 **请求如何到达后端**，第二周解决的是
**后端服务如何在服务器上稳定运行**。

两周内容合在一起，最重要的不是记住多少命令，而是形成分层排障习惯：

``` text
先确认请求入口
    ↓
再确认 Nginx 路由
    ↓
再确认上游地址
    ↓
再确认 Java 进程
    ↓
再确认端口和监听地址
    ↓
再确认网络与防火墙
    ↓
最后结合应用日志定位根因
```

以后遇到线上问题，尽量按照"先观察现象 → 提出假设 → 执行命令验证 →
查看日志 → 确认根因 → 修改并复测"的方式处理，而不是直接修改配置碰运气。
