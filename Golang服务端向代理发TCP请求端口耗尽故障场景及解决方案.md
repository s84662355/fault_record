# Golang服务端向代理发TCP请求端口耗尽故障场景及解决方案

## 一、故障场景

Golang服务端所有对外TCP请求需通过公司内部代理服务器转发。Golang服务日志频繁出现“connect: cannot assign requested address”错误。

补充背景：系统默认的客户端临时端口范围为32000-61000，可用临时端口数约29000个；服务端未配置TCP连接复用及端口复用参数，且请求处理逻辑中未设置连接超时释放机制。峰值期短连接请求量过大，导致大量临时端口被占用且处于TIME_WAIT状态无法及时回收，可用临时端口耗尽，新的TCP连接因无法分配端口而失败。

## 二、故障排查过程

1. **确认核心错误原因**：“connect: cannot assign requested address”错误是Linux系统客户端端口耗尽的典型表现——当客户端发起TCP连接时，系统需从临时端口池分配一个未使用的端口，若所有临时端口均被占用（或处于不可用状态），则无法分配端口并抛出该错误。结合服务短连接高频请求的特性，初步判断为临时端口耗尽。

2. **查看临时端口使用情况**：在Golang服务端执行`netstat -anp | grep 192.168.1.100:3128 | grep TIME_WAIT | wc -l`，统计与代理服务器通信的TIME_WAIT状态连接数，结果显示高达28000+；执行`netstat -anp | grep 192.168.1.50 | grep -E ":32000|:32001"`，发现临时端口池（32000-61000）内的端口几乎全部被占用，仅剩余不足100个可用端口，验证了端口耗尽的判断。

3. **查看系统临时端口配置**：执行`sysctl -a | grep net.ipv4.ip_local_port_range`，输出结果为“net.ipv4.ip_local_port_range = 32000 61000”，确认默认临时端口范围可用数约29000个；执行`sysctl -a | grep net.ipv4.tcp_tw_reuse`和`sysctl -a | grep net.ipv4.tcp_tw_recycle`，发现两个参数均为0（未开启），TIME_WAIT连接需等待60秒默认时长才能回收，进一步加剧了端口占用。

4. **排查Golang服务连接配置**：检查Golang服务代码，发现发起TCP请求时使用`net.Dial("tcp", "192.168.1.100:3128")`默认方式，未配置长连接复用；且请求完成后仅关闭连接，未设置`SO_REUSEADDR`（端口复用）参数，也未对TIME_WAIT连接回收做优化，导致每次请求均占用新的临时端口，端口释放效率远低于占用效率。

5. **验证端口耗尽影响**：通过压力测试工具在服务端模拟向代理服务器发起高频短连接请求，当每秒请求量超过500时，开始出现“cannot assign requested address”错误；当请求量达到800+时，错误率超过50%，与故障现象完全一致，最终确认核心问题为高频短连接导致临时端口耗尽。

## 三、解决方案
1. **调整系统参数：扩大临时端口范围+加速TIME_WAIT回收**：临时扩大客户端临时端口范围，增加可用端口数量；同时开启TIME_WAIT复用和快速回收，提升端口释放效率。
- 临时调整命令：
`sysctl -w net.ipv4.ip_local_port_range="10000 65535"`（扩大端口范围至55535个）
`sysctl -w net.ipv4.tcp_tw_reuse=1`（允许复用TIME_WAIT状态的端口）
`sysctl -w net.ipv4.tcp_tw_recycle=1`（快速回收TIME_WAIT连接）
- 永久生效配置：将上述参数写入`/etc/sysctl.conf`文件，执行`sysctl -p`加载配置。

2. **配置Golang服务：启用端口复用**：在创建TCP连接时，通过`syscall`设置`SO_REUSEADDR`选项，允许系统复用处于TIME_WAIT状态的端口，进一步提升端口利用率。核心代码片段（集成到连接池的createConn方法中）：
`import "syscall"`

`func (p *ConnPool) createConn() (net.Conn, error) {`
`dialer := &net.Dialer{`
`Timeout:   5 * time.Second,`
`KeepAlive: 30 * time.Second,`
`Control: func(network, address string, c syscall.RawConn) error {`
`return c.Control(func(fd uintptr) {`
`// 启用端口复用`
`syscall.SetsockoptInt(int(fd), syscall.SOL_SOCKET, syscall.SO_REUSEADDR, 1)`
`})`
`},`
`}`
`conn, err := dialer.Dial("tcp", "192.168.1.100:3128")`
`if err != nil {`
`log.Printf("创建长连接失败：%v", err)`
`return nil, err`
`}`
`return conn, nil`
`}`

3. **验证故障解决效果**：部署优化后的Golang服务，执行`netstat -anp | grep 192.168.1.100:3128 | grep TIME_WAIT | wc -l`，TIME_WAIT连接数稳定在500以下；查看服务日志，“cannot assign requested address”错误完全消失；通过`ss -s`查看端口使用情况，可用临时端口充足，无端口耗尽风险。

## 四、故障总结

本次故障核心原因是Golang服务端采用高频短连接向代理服务器发起请求，未配置连接复用机制，导致系统临时端口被快速占满，且TIME_WAIT连接无法及时回收，最终引发端口耗尽，新连接因无法分配端口而失败。Linux系统的客户端临时端口是稀缺资源，短连接场景下若请求频率过高，极易出现端口耗尽问题。

关键解决思路：核心是通过“长连接复用+连接池管理”从根源减少临时端口占用，避免高频创建新连接；辅助通过扩大系统临时端口范围、开启TIME_WAIT复用/回收、启用端口复用等配置，提升端口资源的利用率和释放效率，多维度解决端口耗尽问题。