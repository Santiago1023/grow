# eBPF

eBPF lets us run our own code safely inside the Linux kernel, without changing the kernel itself. These notes cover what it is, its key features, how eBPF programs are created, and the questions I had after the class.

---

## Introduction

eBPF can be used for many reasons:

- kernel monitoring
- network packet processing

Here the [Linux Network Stack](../03-linux-network-stack/index.md) becomes very relevant, because it helps us understand a little bit more the functionality of each part of the stack.

In L2 we saw a component called eBPF/XDP connected to the interface input. At this early point we can run eBPF/XDP programs and take some decisions:

- return the packet to the Linux stack, and let it go as it is
- drop the packet
- redirect the packet to another point in the kernel

eBPF can be used in two ways:

- to **shortcut** part of the Linux stack
- to **cooperate** with the Linux kernel

---

## From BPF to eBPF

### Berkeley Packet Filter (BPF)

BPF is a generic **in-kernel, event-based virtual CPU**, initially used as a packet filter by the packet capture tool tcpdump (via libpcap).

- In-kernel:
    - no overhead from syscalls and kernel/user context switching
    - processes the event as soon as it comes
- Event-based:
    - network packets
- Virtual CPU:
    - safe sandbox

### Special purpose virtual CPU

It is an ad-hoc execution environment, specially crafted for packet filtering purposes.

<figure markdown="span">
  ![Virtual CPU](../images/virtual-cpu.png){ width="400" }
  <figcaption>Virtual CPU (source: Software Networking course)</figcaption>
</figure>

### Extended Berkeley Packet Filter (eBPF)

eBPF extends the kernel code in a safe and portable way. It is a safe environment to inject user code into kernel code.

- **BPF:** virtual CPU for packet capture.
- **eBPF:** also a virtual CPU architecture, but different from BPF: it has a different instruction set and many other differences.

It can see every packet, and decide whether to discard or allow it in the very early steps.

---

## Key features

### 1. Runtime bytecode injection

eBPF programs can be dynamically created and injected in the kernel at run-time.

This is a really interesting and useful functionality, because you do not need a Linux patch (it takes a lot of time) or a kernel module to run your own code: you can inject it as part of the kernel.

Basically:

```text
create a new eBPF program --> inject it in the kernel --> use the new function in the kernel
```

An example that we saw in class shows that eBPF is more generic than only the networking stack: Linux had a vulnerability and Cloudflare was exposed. They did not wait for an official Linux patch release, because with eBPF they could fix it.

!!! note
    There is no need to recompile the kernel.

### 2. Safe

Safety is achieved with:

- a **sandbox**, which prevents possible critical conditions at run-time
- a **verifier**, which checks the code and can refuse to inject it in the sandbox

The verifier checks a lot of things (program size, max number of instructions...), so eBPF does not support completely arbitrary programs.

!!! note
    Part of learning eBPF is learning about the verifier, because sometimes it could say your program is unsafe even if it is not.

### 3. Efficient

- The BPF runtime consumes a small amount of resources.
- The BPF runtime is close to the kernel events that have to be processed.
- The BPF bytecode is either interpreted or (in recent kernels) translated into native assembly code (e.g., x64) at run-time with a just-in-time translator (see [What is JIT?](#what-is-jit)).

### 4. React to generic kernel events

eBPF code is hooked to a kernel event. Some possible events:

- network packet received
- message (socket-layer) received
- data written to disk
- page fault in memory
- file in the `/etc` folder being modified

In general, any kernel event can potentially be intercepted.

### 5. Intercepting events: on-path vs aside

Depending on the type of event occurring:

- The **actual** event can be delivered to eBPF.
- A **copy** of the event can be delivered to eBPF, while the original continues its way in the kernel completely unmodified.

### 6. Memory for stateful processing

- There is a defined memory area to save the eBPF program state (for stateful processing).
- It is preformatted memory, instead of an unstructured vanilla memory page:
    - Data access is arbitrated by proper structures, called **maps**.
    - There is no need to keep track of the allocated memory and release it when not needed.

#### Why shared memory?

In principle it seems that the memory is only used to save the internal state of the eBPF code, but there are a lot of cases in which this memory has to be shared:

- **Case 1:** export data from the kernel to user space.
- **Case 2:** data pushed by user space to the kernel.
- **Case 3:** data shared between different eBPF programs in cascade.
- **Case 4:** data shared between the same eBPF program, running on different CPU cores (when no per-CPU maps are used).

eBPF decouples the state from the code:

- The eBPF bytecode is stateless.
- Persistent data is saved in maps, which contain the state/configuration of a program.
- **Per-CPU maps:** multiple instances of the same map, private to each CPU.

### 7. Multiple hook points for networking

- Several hook points (kernel events) open the possibility to implement network functions at different layers of the networking stack.
- The metadata associated with the packet (and dispatched to the eBPF program) and the allowed actions change according to the hook point used.

#### eXpress Data Path (XDP)

XDP is a high performance hook point that allows running eBPF programs at the earliest networking driver stage. For more details, see [What is XDP?](#what-is-xdp).

Possible use cases:

- early packet discard
- firewalling
- load balancing
- forwarding

XDP native vs XDP generic:

- **XDP native:** XDP support is provided in the network device driver. eBPF is called with the "raw packet", before Linux creates the skb.
- **XDP generic:** offers XDP support for drivers that do not provide XDP native.

### 8. Service chains

- eBPF programs can be connected to any physical/virtual NIC and any tunnel adapter.
- eBPF programs can be chained together to create complex (and modular) services:
    - This makes it possible to split a complex function into multiple components.
    - Communication can happen through "tail calls".
    - Although less efficient, eBPF programs can be connected through virtual adapters.

### 9. Helpers

Helpers are functions implemented natively in the Linux kernel, which can be called (as an assembly function call) from the eBPF bytecode.

They are used to:

- implement complex processing that is impossible in eBPF
- offer controlled access to other portions of the Linux kernel

Maps, in fact, are not made with "plain" memory, but are structured according to different types (hash, array, etc.). Interaction with maps is possible through helpers, such as:

- `bpf_map_lookup_elem()`
- `bpf_map_update_elem()`
- `bpf_map_delete_elem()`

### 10. Portable

BPF bytecode is hardware independent, hence it can be executed on any architecture.

---

## Creating eBPF programs

### Licensing

- Kernel code in Linux has to be GPL.
- Injected eBPF code may be non-GPL.

The idea of the GPL: if you do something, you must share it and show it.

### Polycube

Its goal is to define, implement and validate an architecture that enables the creation of fast, lightweight, dynamically loadable network functions running in the Linux kernel. It exploits the eBPF technology, and the functions can be easily chained in order to create complex services.

### BTF: BPF Type Format

BTF is a format designed to represent type information in the Linux kernel and eBPF programs. It describes arbitrary types through a graph of type kinds.

- It is used to statically check user programs in the kernel.
- It is also used by certain eBPF program types to allow direct in-kernel memory access (still read-only) without necessitating ad-hoc helpers.
- It is used by eBPF loaders to parse eBPF programs and generate skeletons.

### CO-RE: Compile Once, Run Everywhere

!!! note
    BPF portability is the ability to write a BPF program that will successfully compile, pass kernel verification, and work correctly across different kernel versions without the need to recompile it for each particular kernel.

---

## Performance in high-speed networks

In the different classes, Professor Fulvio taught us a way to think about architectural design, to avoid bottlenecks and have good performance in high-speed networks.

Think of huge networks where packets arrive every single moment: you must have a good architecture of the stack in order to fulfill the high demand, because every single packet has to be processed, and this costs CPU time.

The question is what kind of decisions and what kind of architecture we need to reduce bottlenecks as much as possible, and to obtain good performance from the applications and the servers.

### SmartNICs

- **General purpose CPU:** can be used to offload eBPF (e.g., XDP) programs.
- **Additional hardware accelerators:** can be used to delegate specific tasks to the NIC.

---

## Answers to my questions

### What is XDP?

I found some definitions:

!!! quote "[Red Hat Developer](https://developers.redhat.com/blog/2018/12/06/achieving-high-performance-low-latency-networking-with-xdp-part-1#xdp__from_zero_to_14_mpps)"
    This technology allows you to implement new networking features (and/or re-implement existing ones) via custom extended BPF (eBPF) programs attached to the kernel packet processing deep down the stack, killing the overhead of socket buffers (SKBs) management, reducing the per-packet memory management overhead, and allowing more-effective bulking. XDP eBPF programs have access to helpers for packet manipulation and packet forwarding, offering almost unlimited opportunity to change and extend the kernel behavior without the need to add new in-kernel code—and, while at it, reaching a higher possible processing speed. A modern driver with XDP support can easily handle more than 14 Mpps.

    XDP allows you to attach an eBPF program to a lower-level hook inside the kernel.

!!! quote "[Datadog blog](https://www.datadoghq.com/blog/xdp-intro/)"
    XDP is a Linux networking feature that enables you to create high-performance packet-processing programs that run in the kernel. Built on extended Berkeley Packet Filter (eBPF), XDP provides a mechanism to process network packets earlier and faster than is possible through the kernel's native network stack.

The next notes are from the Datadog blog.

#### Challenges with the traditional network stack

The Linux network stack is designed to be flexible and support many networking protocols and features, but the cost of this is high overhead. By default, packets go through a large number of steps before they can be passed to any application.

What happens with a packet when it arrives at a NIC?

1. The packet is transferred into a ring buffer in the kernel called `rx_ring`.
2. The packet is then copied to an instance of a data structure in the kernel network stack called an `sk_buff`, which stores the raw packet data and packet metadata. (This data structure provides a rich set of packet-processing features.)
3. The packet is directed to the appropriate packet handler.

!!! note
    The `sk_buff` data structure type is also known as a socket buffer or SKB. It is used to store information about the packet, such as its size, protocol, and other metadata.

The high overhead of native network processing is particularly problematic for applications that require high performance. One way to improve the efficiency of packet processing would be to process the packet before it gets copied to an `sk_buff` struct.

#### Packet flow in the kernel with XDP

An XDP program is an eBPF-based program that typically runs at a hook point in the NIC driver. Normally an XDP program operates on the `rx_ring` buffer before the packet gets copied to an `sk_buff`. This design allows XDP packet handlers to run extremely early, with the speed and safety of eBPF programs.

<figure markdown="span">
  ![Datadog explanation of XDP packet flow](../images/datadog-xdp-flow.png){ width="600" }
  <figcaption>Datadog explanation of XDP packet flow (source: Datadog blog page)</figcaption>
</figure>

The packet arrives at the NIC and is picked up by the NIC driver. In the driver we have an XDP hook that allows an XDP program to process the packet immediately in the eBPF virtual machine. The XDP program can:

- **redirect** the packet to another NIC
- **re-transmit** it out of the same NIC
- **drop** the packet
- **pass** it, to continue through to the network stack

#### The mechanism of XDP programs

XDP programs run with a limited set of predefined actions and predefined execution modes.

Some conditions before an XDP program runs:

- An XDP program is attached to a specific NIC in a machine and can process incoming packets from that NIC only.
- An XDP program is visible only to incoming packets.
- The Linux kernel defines a struct called `xdp_md` that contains information about an incoming packet. The `xdp_md` struct is lightweight and optimized for fast packet processing. You can use it to process and manipulate the packet in an XDP program.

#### XDP return codes (XDP actions)

XDP programs use the return codes to determine the action the Linux kernel should perform on a network packet:

| Return code | Action |
|---|---|
| `XDP_PASS` | The packet should be passed up the traditional Linux network stack |
| `XDP_DROP` | The packet should be dropped |
| `XDP_TX` | The packet should be transmitted out of the same NIC through which it was received |
| `XDP_REDIRECT` | The packet should be redirected to another NIC |
| `XDP_ABORTED` | The XDP program returns this code automatically when it encounters an error during execution |

#### XDP execution modes

- **Offloaded (on the NIC):** some NICs (SmartNICs) offer the ability to completely offload the XDP program from the CPU to the NIC itself. (This is the preferred mode, extremely fast.)
- **Native (in the NIC driver):** see [eXpress Data Path (XDP)](#express-data-path-xdp).
- **Generic (in the traditional network stack):** some NIC drivers lack an integration with XDP, so the XDP program is loaded as a generic program that is handled by the Linux kernel's traditional network stack (performance will be slower).

!!! note
    XDP programs, like all other eBPF programs, can communicate with other eBPF programs or with user space through a concept called eBPF maps.

!!! info
    The answers to the next three questions were written by Claude.

### What is JIT?

**In one sentence:** JIT (Just-In-Time) is a compiler inside the kernel that translates the eBPF bytecode into native machine code when the program is loaded.

The eBPF bytecode is made for a **virtual** CPU, so the real CPU (x86, ARM...) cannot execute it directly. The kernel has two options:

| | Interpreter | JIT |
|---|---|---|
| How it works | Reads each bytecode instruction and executes the equivalent operation, every time the program runs | Translates the whole program once, when it is loaded |
| Cost for each event | High, because every instruction has to be decoded again | Low, because the CPU runs native code directly |

The path of a program is:

```text
C code --(clang)--> eBPF bytecode --(load)--> verifier --> JIT --> native code --> runs on each event
```

- The JIT runs **after** the verifier, so only programs accepted as safe are translated.
- It is the reason why eBPF can be portable and fast at the same time: the bytecode is the same for every architecture, and each kernel translates it for its own CPU.
- With XDP it matters a lot, because the program runs once **for every packet**. A small cost per run, multiplied by millions of packets per second, is a lot of CPU time.

To check if it is enabled (`0` = disabled, `1` = enabled, `2` = enabled with debug output):

```bash
sysctl net.core.bpf_jit_enable
```

Sources: [kernel documentation](https://docs.kernel.org/admin-guide/sysctl/net.html#bpf-jit-enable), [Cilium BPF guide](https://docs.cilium.io/en/stable/reference-guides/bpf/architecture/)

### What are these kernel events? (kprobes, uprobes, syscalls, tracepoints)

**In one sentence:** they are places in the code where we can attach an eBPF program, and the program runs every time the execution passes through that place.

A **syscall** is different from the other three. It is the event itself: an application asking the kernel for something (open a file, send data, start a process). Kprobes, uprobes and tracepoints are the **mechanisms** used to hook into an event. For example, we can observe a syscall with a tracepoint or with a kprobe.

| Mechanism | Where it hooks | Example | Stable between kernel versions? |
|---|---|---|---|
| **Tracepoint** | Fixed points that the kernel developers placed in the code | `tracepoint/syscalls/sys_enter_execve` | Mostly yes |
| **Kprobe** | Almost any function of the kernel | `kprobe/tcp_connect` | No, the function can be renamed, changed or removed |
| **Uprobe** | A function of a **user-space** program or library | `SSL_write` in OpenSSL, to see the data before it is encrypted | Depends on the version of the program, not on the kernel |

Kprobes and uprobes have a "return" version (**kretprobe** and **uretprobe**), which runs when the function finishes, so we can read its return value.

- **Which one to use:** first look for a tracepoint. If there is none for what we need, use a kprobe. To look inside an application, use a uprobe.
- **Cost:** uprobes are usually the most expensive, because the application has to enter the kernel every time the probe is hit.
- **Relation with XDP:** these hooks are for **observing** the system, and XDP and TC are for **processing packets**. The idea is the same (event -> run the program), but the hook and the allowed actions change.

The "Hello world" of my [project page](project.md) uses `tracepoint/syscalls/sys_enter_execve`: it runs every time a process calls the `execve` syscall to execute a program.

To see the tracepoints available on a machine:

```bash
sudo ls /sys/kernel/tracing/events/            # categories
sudo ls /sys/kernel/tracing/events/syscalls/   # tracepoints of the syscalls
```

Sources: [tracepoints](https://docs.kernel.org/trace/tracepoints.html), [kprobes](https://docs.kernel.org/trace/kprobes.html), [uprobes](https://docs.kernel.org/trace/uprobetracer.html)


## Key takeaways

- eBPF runs our own code inside the kernel at run-time, without patching or recompiling it.
- The verifier and the sandbox keep the kernel safe, but they also limit the programs we can write.
- The bytecode is stateless: the state is saved in maps, which can be shared with user space, other programs and other CPU cores.
- XDP is the earliest hook point for packets, before the `sk_buff` is created, and this is why it is so fast.

## Open questions

- [x] [What is XDP?](#what-is-xdp)
- [x] [What is JIT?](#what-is-jit)
- [x] [What are these kernel events?](#what-are-these-kernel-events-kprobes-uprobes-syscalls-tracepoints)
- [x] [How does eBPF work in a server with several CPU cores?](#how-does-ebpf-work-in-a-server-with-several-cpu-cores)

---

## Resources

- [Red Hat Developer: high-performance, low-latency networking with XDP](https://developers.redhat.com/blog/2018/12/06/achieving-high-performance-low-latency-networking-with-xdp-part-1#xdp__from_zero_to_14_mpps)
- [Datadog blog: introduction to XDP](https://www.datadoghq.com/blog/xdp-intro/)
- [Cilium BPF guide](https://docs.cilium.io/en/stable/reference-guides/bpf/architecture/)
- [eBPF documentation: concurrency](https://docs.ebpf.io/linux/concepts/concurrency/)
- [My eBPF and io_uring project](project.md)
