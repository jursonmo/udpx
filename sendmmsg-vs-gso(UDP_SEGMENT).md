# Linux sendmmsg 与 sendmmsg + GSO：编程实现对比

## 用户问题

从代码编程的角度来区分下 sendmmsg 和 “sendmmsg + GSO” 的区别。

## 核心结论

两者使用的都是 Linux `sendmmsg()` 系统调用。核心区别在于如何组织 `mmsghdr`、`iovec`，以及是否通过 CMSG 设置 `UDP_SEGMENT`。

在 Go 中，两者都可以使用 `golang.org/x/net/ipv4` 的 `WriteBatch(messages, 0)`，区别在于 `messages` 的构造方式。

## 一、两种方式的数据结构区别

假设有四个已经完成 VPN 封装的 UDP payload，目的 IP 和端口相同：

```go
packet1 := make([]byte, 1400)
packet2 := make([]byte, 1400)
packet3 := make([]byte, 1400)
packet4 := make([]byte, 800)
```

### 1.1 普通 sendmmsg

```mermaid
flowchart LR
    S["sendmmsg(fd, msgs, 4, 0)"] --> M0["msg[0] / iovlen=1"] --> I0["iov[0]"] --> P1["packet1: 1400 B"]
    S --> M1["msg[1] / iovlen=1"] --> I1["iov[0]"] --> P2["packet2: 1400 B"]
    S --> M2["msg[2] / iovlen=1"] --> I2["iov[0]"] --> P3["packet3: 1400 B"]
    S --> M3["msg[3] / iovlen=1"] --> I3["iov[0]"] --> P4["packet4: 800 B"]
```

4 个 Message，每个 Message 包含一个 iovec，不设置 UDP_SEGMENT。

### 1.2 sendmmsg + GSO

```mermaid
flowchart LR
    S["sendmmsg(fd, msgs, 1, 0)"] --> M["msg[0]<br/>iovlen=4<br/>UDP_SEGMENT=1400"]
    M --> I0["iov[0]"] --> P1["packet1: 1400 B"]
    M --> I1["iov[1]"] --> P2["packet2: 1400 B"]
    M --> I2["iov[2]"] --> P3["packet3: 1400 B"]
    M --> I3["iov[3]"] --> P4["packet4: 800 B"]
```

1 个 Message 包含 4 个 iovec，总 payload 为 5000 B，通过 CMSG 指定分段大小为 1400 B。

| 参数 | sendmmsg | sendmmsg + GSO |
|---|---:|---:|
| mmsghdr 数量 | 4 | 1 |
| 每个 mmsghdr 的 iovlen | 1 | 4 |
| iovec 总数量 | 4 | 4 |
| UDP_SEGMENT | 未设置 | 1400 |
| 系统调用次数（理想情况下） | 1 | 1 |
| 初始逻辑 UDP 消息数量 | 4 | 1 |
| 最终 UDP 报文数量 | 4 | 4 |
| sendmmsg 全部成功时的返回值 | 4 | 1 |

## 二、Golang 代码对比

Linux 上 `ipv4.PacketConn.WriteBatch()` 底层使用 `sendmmsg()`。

### 2.1 公共初始化代码

以下为发送逻辑片段，共用这些初始化代码。所需包：`net`、`encoding/binary`、`unsafe`、`golang.org/x/net/ipv4` 和 `golang.org/x/sys/unix`。

```go
conn, err := net.ListenUDP("udp4", nil)
if err != nil {
    return
}
defer conn.Close()

pc := ipv4.NewPacketConn(conn)

dst := &net.UDPAddr{
    IP:   net.ParseIP("192.168.1.100"),
    Port: 9000,
}

packets := [][]byte{
    make([]byte, 1400),
    make([]byte, 1400),
    make([]byte, 1400),
    make([]byte, 800),
}
```

### 2.2 普通 sendmmsg

```go
msgs := make([]ipv4.Message, len(packets))
for i, packet := range packets {
    msgs[i] = ipv4.Message{
        Buffers: [][]byte{packet},
        Addr:    dst,
    }
}
n, err := pc.WriteBatch(msgs, 0)
```

等价的显式结构：

```go
msgs := []ipv4.Message{
    {Buffers: [][]byte{packets[0]}, Addr: dst},
    {Buffers: [][]byte{packets[1]}, Addr: dst},
    {Buffers: [][]byte{packets[2]}, Addr: dst},
    {Buffers: [][]byte{packets[3]}, Addr: dst},
}
```

全部成功时 `n == 4`。每个 Message 对应一个 UDP 报文。

### 2.3 sendmmsg + GSO

首先构造 UDP_SEGMENT CMSG：

```go
func makeGSOCmsg(segmentSize uint16) []byte {
    oob := make([]byte, unix.CmsgSpace(2))
    hdr := (*unix.Cmsghdr)(unsafe.Pointer(&oob[0]))
    hdr.Level = unix.IPPROTO_UDP
    hdr.Type = unix.UDP_SEGMENT
    hdr.SetLen(unix.CmsgLen(2))

    offset := unix.CmsgLen(0)
    binary.NativeEndian.PutUint16(oob[offset:offset+2], segmentSize)
    return oob
}
```

发送代码：

```go
msgs := []ipv4.Message{
    {
        Buffers: packets,
        Addr:    dst,
        OOB:     makeGSOCmsg(1400),
    },
}
n, err := pc.WriteBatch(msgs, 0)
```

全部成功时 `n == 1`，对应四个 UDP 报文。`Buffers` 是 `[][]byte`，底层通过 iovec 提交，因此无需在用户态将四个 payload 拷贝到一块连续内存中。

### 2.4 核心代码并列对比

```go
// 普通 sendmmsg（p1~p4 为对应的四个 payload）
msgs := []ipv4.Message{
    {Buffers: [][]byte{p1}, Addr: dst},
    {Buffers: [][]byte{p2}, Addr: dst},
    {Buffers: [][]byte{p3}, Addr: dst},
    {Buffers: [][]byte{p4}, Addr: dst},
}
pc.WriteBatch(msgs, 0)
```

```go
// sendmmsg + GSO
msgs := []ipv4.Message{
    {
        Buffers: [][]byte{p1, p2, p3, p4},
        Addr:    dst,
        OOB:     makeGSOCmsg(1400),
    },
}
pc.WriteBatch(msgs, 0)
```

核心变化只有两个：将多个 Message 的 Buffers 放到同一个 Message 中，并增加 UDP_SEGMENT 对应的 OOB 数据。

## 三、理解 Buffers 和 Message 的关系

```go
type Message struct {
    Buffers [][]byte
    OOB     []byte
    Addr    net.Addr
    N       int
    NN      int
    Flags   int
}
```

Buffers 中的多个 `[]byte` 并不天然代表多个 UDP 报文。假设 p1、p2、p3 都是 1400 B。

### 情况一：多个 Message，不使用 GSO

```go
msgs := []ipv4.Message{
    {Buffers: [][]byte{p1}, Addr: dst},
    {Buffers: [][]byte{p2}, Addr: dst},
    {Buffers: [][]byte{p3}, Addr: dst},
}
```

### 情况二：一个 Message，不使用 GSO

```go
msgs := []ipv4.Message{
    {Buffers: [][]byte{p1, p2, p3}, Addr: dst},
}
```

发送一个 4200 B 的 UDP Datagram，可能发生 IP 分片或因 MTU 限制而失败。

### 情况三：一个 Message，使用 GSO

```go
msgs := []ipv4.Message{
    {Buffers: [][]byte{p1, p2, p3}, Addr: dst, OOB: makeGSOCmsg(1400)},
}
```

```mermaid
flowchart TB
    subgraph A["情况一：3 个 Message，无 GSO"]
        A1["msg0: p1"] --> AU1["UDP 1: 1400 B"]
        A2["msg1: p2"] --> AU2["UDP 2: 1400 B"]
        A3["msg2: p3"] --> AU3["UDP 3: 1400 B"]
    end
    subgraph B["情况二：1 个 Message，无 GSO"]
        B1["msg0: p1 + p2 + p3"] --> BU["1 个 UDP: 4200 B"]
    end
    subgraph C["情况三：1 个 Message，有 GSO"]
        C1["msg0: p1 + p2 + p3"] --> G["UDP_SEGMENT=1400"]
        G --> CU1["UDP 1: 1400 B"]
        G --> CU2["UDP 2: 1400 B"]
        G --> CU3["UDP 3: 1400 B"]
    end
```

- `Message`：决定普通 UDP 发送时的消息边界。
- `Buffers`：描述一个 Message 由哪些内存块组成。
- `UDP_SEGMENT`：决定一个 Message 如何拆分为多个 UDP 报文。

UDP_SEGMENT 指定的是 payload 分段长度，不包含 UDP Header，也不会按 iovec 边界切分。

## 四、Linux C 语言底层接口对比

```c
struct mmsghdr {
    struct msghdr msg_hdr;
    unsigned int  msg_len;
};

struct msghdr {
    void         *msg_name;
    socklen_t     msg_namelen;
    struct iovec *msg_iov;
    size_t        msg_iovlen;
    void         *msg_control;
    size_t        msg_controllen;
    int           msg_flags;
};
```

| Golang | Linux C |
|---|---|
| `[]ipv4.Message` | `struct mmsghdr[]` |
| `Message.Buffers` | `msg_iov` |
| `len(Message.Buffers)` | `msg_iovlen` |
| `Message.Addr` | `msg_name` |
| `Message.OOB` | `msg_control` |
| `len(Message.OOB)` | `msg_controllen` |
| `Message.N` | `msg_len` |

以下片段假设 fd、dst 和四个报文 buffer 已初始化。使用 `sendmmsg` 时需要 GNU 扩展声明（例如在包含头文件前定义 `_GNU_SOURCE`）。

### 4.1 普通 sendmmsg

```c
struct mmsghdr msgs[4] = {0};
struct iovec iov[4] = {
    { .iov_base = packet1, .iov_len = 1400 },
    { .iov_base = packet2, .iov_len = 1400 },
    { .iov_base = packet3, .iov_len = 1400 },
    { .iov_base = packet4, .iov_len = 800  },
};

for (int i = 0; i < 4; i++) {
    msgs[i].msg_hdr.msg_name = &dst;
    msgs[i].msg_hdr.msg_namelen = sizeof(dst);
    msgs[i].msg_hdr.msg_iov = &iov[i];
    msgs[i].msg_hdr.msg_iovlen = 1;
}
int n = sendmmsg(fd, msgs, 4, 0);
```

### 4.2 sendmmsg + GSO

```c
struct mmsghdr msgs[1] = {0};
struct iovec iov[4] = {
    { .iov_base = packet1, .iov_len = 1400 },
    { .iov_base = packet2, .iov_len = 1400 },
    { .iov_base = packet3, .iov_len = 1400 },
    { .iov_base = packet4, .iov_len = 800  },
};

// 对齐 CMSG 控制数据
union {
    struct cmsghdr align;
    char buf[CMSG_SPACE(sizeof(uint16_t))];
} control = {0};

msgs[0].msg_hdr.msg_name = &dst;
msgs[0].msg_hdr.msg_namelen = sizeof(dst);

// 一个 Message 关联四个 iovec
msgs[0].msg_hdr.msg_iov = iov;
msgs[0].msg_hdr.msg_iovlen = 4;

// 设置辅助控制信息
msgs[0].msg_hdr.msg_control = control.buf;
msgs[0].msg_hdr.msg_controllen = sizeof(control.buf);

struct cmsghdr *cmsg = CMSG_FIRSTHDR(&msgs[0].msg_hdr);
cmsg->cmsg_level = IPPROTO_UDP;
cmsg->cmsg_type = UDP_SEGMENT;
cmsg->cmsg_len = CMSG_LEN(sizeof(uint16_t));

uint16_t segment_size = 1400;
memcpy(CMSG_DATA(cmsg), &segment_size, sizeof(segment_size));

int n = sendmmsg(fd, msgs, 1, 0);
```

两种方式都没有用户态 payload 拼接 Copy，但普通发送仍存在用户态到内核态的数据拷贝。

## 五、真正的 sendmmsg + GSO 批量发送场景

只有一个 GSO Message 时，直接使用 sendmsg() 也可以完成。组合方案真正有价值的场景是一次系统调用发送多个 GSO Message，各自可以有不同目的地址和分段大小。

假设 p1~p9 的长度依次为 1400、1400、1400、800、800、500、1200、1200、600 B。

```go
msgs := []ipv4.Message{
    {Buffers: [][]byte{p1, p2, p3}, Addr: dstA, OOB: makeGSOCmsg(1400)},
    {Buffers: [][]byte{p4, p5, p6}, Addr: dstA, OOB: makeGSOCmsg(800)},
    {Buffers: [][]byte{p7, p8}, Addr: dstB, OOB: makeGSOCmsg(1200)},
    {Buffers: [][]byte{p9}, Addr: dstB},
}
n, err := pc.WriteBatch(msgs, 0)
```

```mermaid
flowchart TB
    M0["Message 0: Server A<br/>GSO=1400<br/>1400 + 1400 + 1400 B"] --> S
    M1["Message 1: Server A<br/>GSO=800<br/>800 + 800 + 500 B"] --> S
    M2["Message 2: Server B<br/>GSO=1200<br/>1200 + 1200 B"] --> S
    M3["Message 3: Server B<br/>无 GSO: 600 B"] --> S
    S["sendmmsg(fd, msgs, 4, 0)<br/>一次系统调用"] --> K["Linux UDP/IP 协议栈及分段"]
    K --> A["Server A: 6 个 UDP 报文"]
    K --> B["Server B: 3 个 UDP 报文"]
```

一次系统调用，四个 Message，九个最终 UDP 报文。普通 UDP Message 与 GSO Message 可以混合在同一次 sendmmsg 中发送。(莫：其实p9 可以跟p7、p8 一起发送，因为p9 的目的地址也是dstB, 虽然p9 跟p7p8 的长度不一样，可以作为p7p8批次的最后一个报文的)

## 六、Linux 内核执行逻辑区别

以下是简化逻辑，并非内核源码。

```c
// 普通 sendmmsg
for (i = 0; i < 4; i++) {
    udp_sendmsg(msgs[i]);
    // 各 Message 独立经过 UDP/IP 协议栈
    // 构造 SKB、路由处理、协议头处理、发送队列
}
```

```c
// sendmmsg + GSO
for (i = 0; i < 1; i++) {
    udp_sendmsg(msgs[i]);
    // 构造 GSO 大报文，设置 gso_size = 1400
    // 进入 UDP/IP 协议栈，尽可能延迟分段
    // 由内核或网卡拆分为四个报文
}
```

```mermaid
flowchart TB
    subgraph A["普通 sendmmsg"]
        AS["1 次 syscall"] --> A1["Message 1"] --> K1["UDP/IP/SKB"] --> U1["UDP 1"]
        AS --> A2["Message 2"] --> K2["UDP/IP/SKB"] --> U2["UDP 2"]
        AS --> A3["Message 3"] --> K3["UDP/IP/SKB"] --> U3["UDP 3"]
        AS --> A4["Message 4"] --> K4["UDP/IP/SKB"] --> U4["UDP 4"]
    end
    subgraph B["sendmmsg + GSO"]
        BS["1 次 syscall"] --> BM["GSO Message"] --> BK["UDP/IP/GSO SKB"] --> G["软件或硬件分段"]
        G --> BU1["UDP 1"]
        G --> BU2["UDP 2"]
        G --> BU3["UDP 3"]
        G --> BU4["UDP 4"]
    end
```

两种方式的系统调用次数相同，但 GSO 大报文尽可能共享协议栈处理过程，从而减少逐包处理开销。实际 SKB 数量和分段位置取决于内核、路由和网卡能力。

## 七、最容易写错的地方：GSO 不按照 iovec 边界切分

假设三个 VPN UDP 报文：

```go
p1 := make([]byte, 1400)
p2 := make([]byte, 800)
p3 := make([]byte, 1400)
```

错误的分组方式（API 可以提交，但破坏原始报文边界）：

```go
msgs := []ipv4.Message{
    {Buffers: [][]byte{p1, p2, p3}, Addr: dst, OOB: makeGSOCmsg(1400)},
}
```

固定宽度 ASCII 图比流程图更适合展示字节边界（示意，非严格比例）：

```text
原始 iovec 边界：
|       p1: 1400       | p2: 800 |       p3: 1400       |
                                | p3 前600 | p3 后800 |

GSO 按 1400 B 切分：
|       UDP 1          |          UDP 2     | UDP 3   |
|       p1: 1400       | p2: 800 + p3: 600  | p3: 800 |
```

```mermaid
flowchart LR
    P1["p1: 1400 B"] --> U1["UDP 1: 1400 B"]
    P2["p2: 800 B"] --> U2["UDP 2: 1400 B"]
    P3["p3: 1400 B"] -->|"前 600 B"| U2
    P3 -->|"后 800 B"| U3["UDP 3: 800 B"]
```

UDP 2 包含完整 p2 和 p3 的前 600 B，UDP 3 则包含 p3 的剩余部分，因此破坏 VPN 原始报文边界。

正确的分组方式：

```go
msgs := []ipv4.Message{
    {Buffers: [][]byte{p1, p2}, Addr: dst, OOB: makeGSOCmsg(1400)},
    {Buffers: [][]byte{p3}, Addr: dst},
}
```

```mermaid
flowchart LR
    M0["Message 0: GSO=1400"] --> U1["p1: 1400 B"]
    M0 --> U2["p2: 800 B"]
    M1["Message 1: 无 GSO"] --> U3["p3: 1400 B"]
```

单个 GSO Message 中，除最后一个报文可以较短之外，其余报文必须等长，才能保持原始报文边界。这也是组合方案需要实现报文分组算法的原因。

## 八、完整总结

| 编程层面对比 | sendmmsg | sendmmsg + GSO |
|---|---|---|
| Golang API | WriteBatch | WriteBatch |
| Linux API | sendmmsg | sendmmsg |
| Message 数量 | 等于原始报文数量 | 小于或等于原始报文数量 |
| 每个 Message 的 Buffers | 通常一个报文 | 可以包含多个报文 |
| OOB | 不需要 GSO 信息 | 设置 UDP_SEGMENT |
| CMSG Level | 无特殊要求 | IPPROTO_UDP |
| CMSG Type | 无特殊要求 | UDP_SEGMENT |
| CMSG Data | 无特殊要求 | uint16 分段长度（本机字节序） |
| 是否需要报文分组算法 | 否 | 是 |
| 是否需要用户态拼接 Copy | 否 | 否，使用 iovec |
| 是否减少 syscall | 是 | 是 |
| 是否减少协议栈逐包处理 | 通常不能 | 是 |
| 是否支持任意报文长度组合 | 是 | 单个 GSO Message 受限 |
| 是否支持不同目的地址 | 是 | 不同 Message 可以 |
| 返回值 | 已提交的 Message 数量 | 已提交的 Message 数量 |
| 最低 Linux 版本 | 3.0 | 4.18 |

上述代码为核心接口对比片段，不包含完整错误处理、部分发送重试及 GSO 降级逻辑，未实际编译运行验证。实际使用还须遵守 MTU、分段数量、总长度和发送属性一致性等限制。

```mermaid
flowchart TD
    S["sendmmsg：系统调用层批量发送"] --> M["多个 Message"]
    M --> I["iovec：一个 Message 引用多个内存块"]
    M --> G["UDP_SEGMENT：内核协议栈层分段优化"]
    I --> P["避免用户态拼接 Copy"]
    G --> U["多个独立 UDP Datagram"]
```

**sendmmsg 是系统调用层面的批量发送优化，GSO 是内核网络协议栈层面的批量发送优化，iovec 是用户态内存组织层面的优化。三者相互独立，又可以组合使用。**

## 参考资料

- [Linux sendmmsg(2)](https://man7.org/linux/man-pages/man2/sendmmsg.2.html)
- [Linux udp(7)：UDP_SEGMENT](https://man7.org/linux/man-pages/man7/udp.7.html)
- [Linux Segmentation Offloads](https://docs.kernel.org/networking/segmentation-offloads.html)
- [Go ipv4.PacketConn.WriteBatch](https://pkg.go.dev/golang.org/x/net/ipv4#PacketConn.WriteBatch)
