# Nginx故障场景及解决方案

## 一、故障场景

使用Nginx作为反向代理服务器，后端对接2台Golang应用服务器（端口8081）。部分用户反馈页面加载超时；同时服务器监控显示，Nginx服务器的TCP连接数异常偏高，其中TIME_WAIT状态连接占比超过80%，且持续攀升，已接近系统最大文件描述符限制。

补充背景：网站采用“Nginx反向代理+Golang服务”架构，Nginx负责请求分发、静态资源处理，后端Golang服务处理业务逻辑。此前访问量较低时运行正常，近期因促销活动导致访问量增长30%后，出现上述异常；Nginx与Golang服务之间采用短连接方式通信，未做TCP连接复用相关配置。

## 二、故障排查过程

1. **查看服务器连接状态**：在Nginx服务器执行`netstat -n | awk '/^tcp/ {++state[$NF]} END {for(key in state) print key,"\t",state[key]}'`，输出结果显示TIME_WAIT状态连接数高达12000+，而ESTABLISHED（已建立连接）仅300+，确认TIME_WAIT连接异常堆积。

2. **定位TIME_WAIT连接来源**：执行`netstat -anp | grep TIME_WAIT | grep 8081`，发现大量TIME_WAIT连接的目标端口为8081（即后端Golang服务端口），说明连接堆积发生在Nginx与Golang服务的通信链路中。

3. **检查Nginx与后端通信配置**：查看Nginx配置文件（`/etc/nginx/nginx.conf`）中后端上游服务配置，发现未配置`keepalive`参数，默认采用短连接模式，即每次请求都建立新的TCP连接，请求结束后关闭连接，导致大量连接进入TIME_WAIT状态（Linux下TIME_WAIT默认持续60秒）。

4. **验证Golang服务端配置**：检查后端Golang服务的TCP连接配置，发现未设置连接复用相关参数，且服务端处理完请求后会主动关闭连接，进一步加剧了TIME_WAIT连接堆积。

5. **排除系统参数问题**：查看Linux系统的TCP相关参数（`sysctl -a | grep net.ipv4.tcp`），发现`net.ipv4.tcp_tw_reuse`（是否允许复用TIME_WAIT连接）和`net.ipv4.tcp_tw_recycle`（是否快速回收TIME_WAIT连接）均为0（未开启），但这并非核心原因，核心还是连接复用机制缺失。

## 三、解决方案

1. **配置Nginx与后端的长连接复用**：修改Nginx上游服务配置，添加`keepalive`参数，启用长连接复用。具体配置如下：
`upstream golang_product_service {`
`server 后端Golang服务IP1:8081;`
`server 后端Golang服务IP2:8081;`
`keepalive 100; # 保持100个空闲长连接`
`}`
同时，在对应location配置中添加`proxy_http_version 1.1`和`proxy_set_header Connection ""`，确保长连接生效：
`location /product/ {`
`proxy_pass http://golang_product_service;`
`proxy_http_version 1.1;`
`proxy_set_header Connection "";`
`# 其他配置...`
`}`

2. **优化Golang服务端连接配置**：修改Golang服务代码，启用TCP连接复用（保持长连接），避免服务端主动关闭连接。核心修改如下：
- 在Golang的HTTP服务配置中，设置`ReadTimeout`、`WriteTimeout`和`IdleTimeout`，确保空闲长连接合理复用（而非立即关闭）；
- 示例代码片段：
`server := &http.Server{`
`Addr:         ":8081",`
`ReadTimeout:  5 * time.Second,`
`WriteTimeout: 10 * time.Second,`
`IdleTimeout:  60 * time.Second, // 空闲连接超时时间，需大于Nginx的长连接超时`
`}`
重启Golang服务，使配置生效。

3. **临时调整系统参数加速TIME_WAIT回收（可选）**：为快速缓解当前连接堆积问题，临时开启系统TIME_WAIT复用和快速回收参数（生产环境需根据实际情况评估）：
`sysctl -w net.ipv4.tcp_tw_reuse=1`
`sysctl -w net.ipv4.tcp_tw_recycle=1`
若需永久生效，可将参数写入`/etc/sysctl.conf`文件，执行`sysctl -p`加载配置。

4. **验证故障解决效果**：重启Nginx服务（`nginx -s reload`），等待1-2分钟后再次查看连接状态。此时TIME_WAIT连接数降至1000以下，ESTABLISHED连接数稳定在500左右，网站响应速度恢复正常，用户反馈的超时问题消失。

## 四、故障总结

本次故障核心原因是Nginx与后端Golang服务之间未启用TCP长连接复用，在访问量增长后，大量短连接请求结束后进入TIME_WAIT状态并堆积，占用了大量系统资源（文件描述符、端口），导致新的连接无法建立，最终引发网站响应变慢、访问超时。

关键解决思路：通过配置Nginx的`keepalive`参数和Golang服务的长连接超时参数，实现Nginx与后端服务的连接复用，减少短连接产生的TIME_WAIT连接；临时调整系统参数可快速缓解紧急问题，但核心还是要从架构配置层面解决连接复用问题。

预防措施：1. 新架构部署时，默认配置Nginx与后端服务的长连接复用；2. 针对访问量波动较大的服务，提前评估连接数阈值，优化系统TCP参数；3. 增加服务器连接状态监控告警，当TIME_WAIT连接数超过阈值时及时预警。