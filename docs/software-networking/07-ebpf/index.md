# eBPF

---

## eBPF Introduction

Why eBPF?

eBPF can be used for many reasons:

- kernel monitoring
- network packets processing

Here takes much relevance the Linux Network Stack, because we can understand a little bite more, the functionalities of each part of the stack.

In the L2 we saw a component called eBPF/XDP connected with the interface input, and at this early point we can run eBPF/XDP programs and take some decions:

- return the packet to the linux stack, and leave it go as it is
- drop the packet
- redirect the packet to another point in the kernel

eBPF can definitely be used to **shortcut** part of the Linux stack.
eBPF can also be used to **cooperate** with the Linux kernel.

## eBPF basics

## Berkeley Packet Filter (BPF)

- Generic **in-kernel, envent-based virtual CPU** (initially used as packet filter by packet capture tool tcpdum (via libpcap))
- In-kernel:
    - no syscalls overhead, kernel/user context switching
    - process as soon as the event comes
- Event-based:
    - network packets
- Virtual CPU
    - safe sandbox

## Special purpose virtual CPU

- An-hoc execution environment specially crafted for packet filtering purposes

<figure markdown="span">
  ![Virtual CPU](../images/virtual-cpu.png){ width="400" }
  <figcaption>Virtual CPU (source: Software Networking course)</figcaption>
</figure>

## Extended Berkeley Packet Filter (eBPF)

Extend the kernel code in a safe/portable way. It is a safe space environment to inject user code into kernel code.

BPF virtual cpu for packet capture
eBPF virtual cpu architecture, but different from BPF, instruction set different, many things differents (TODO: see the diferences)

It can see every packet, and know if discard or allow in very earlier steps.

## eBPF Key Features

### 1: Runtime bytecode injection

eBPF programs can be dynamically created and injected in the kernel at run-time.

This is a really interesting and useful functionality because you do not need a linux patch (it takes a lot of time), or add a kernel module to run your own code, you can inject it as part of the kernel.

Basically you:

create a new eBPF program -> inject it in the kernel -> uses the new function in the kernel

An example that we saw in class: eBPF is more generic that only for networking stack. For example, linux had a vulnerability, and cloudflare was exposed, they did not wait until a official Linux patch realese, with eBPF they could fix it.

!!! note
    Not need to recompile the kernel

### 2: Safe

Achieved with a **sandbox** (that prevents possible critical conditions at run-time) and a **verifier** (which checks the code and can refuse to inject it in the sandbox)

The verifier checks a lot of things, program size, max number of instructions, so eBPF does not support completely arbitrary programs.

!!! note
    Part of learning eBPF is learning about the verifier because sometimes it could say you program is unsafe even if it is not

### 3: Efficient

- BPF runtime consumes a little amount of resources
- BPF runtime is close to kernel events that have to be processed
- Assembly BPF bytecode is either interpreted or (in recent kernels) translated into native assembly code (e.g., x64) at run-time with a Just-in-time translator (JIT).

### 4: React to generic kernel events

- eBPF code is hooked to a kernel event

Some possible events:

- network packet received
- message (socket-layer) received
- data written to disk
- page fault in memory
- file in /etc folder being modified

In general any kernel event can be potentially intercepted

### 5: Intercepting events: On-path vs aside

Depending on the type of event ocurring

- The **actual** event can be delivered to eBPF
- A **copy** of the event can be delivered to eBPF, but the original continue its way in the kernel completely unmodified

### 6: Memory for stateful processing

- Defined memory area to save eBPF program state (for stateful processing)
- Performatted memory, instead of unstructured vanilla memory page
    - Data access arbitrated by proper structures, called **maps**
    - Do not need to keep track of the allocated memory, release when not needed

Why shared memory?

In principle it seems that the memory is only to save the internal state of the eBPF code, there are a lot of cases in which this memory has to be shared:

- case 1: export data from the kernel to userspace
- case 2: data pushed by userspace to kernel
- case 3: data shared between different eBPF programs in cascade
- case 4: data shared between the same eBPF program, running on different CPU cores (when no per-CPU maps are used)

eBPF decouples the state from the code
- eBPF bytecode is stateless
- persistent data is saved in maps, which contain the state/configuration of a program
- per-CPU maps: Multiple instances of the same map, private of each CPU

### 7: Multiple hook points for networking

- Several hook points (kernel events) opens the possibility to implement network functions at different layers of the networking stack
-  Metadata associated to the packet (and dispatched to the eBPF program)and allowed actions change according to the hook point used

**eXpress Data Path (XDP)**

- High performance hook point that allows to run eBPF programs at the earliest networking driver stage

Possible use cases:
- early packet discard
- firewalling
- load balancing
- forwarding

XDP generic vs XDP Native

- XDP native: XDP support provided in the netwrok device driver; eBPf is called with "raw packet", before Linux creates the skb
- XDP generic: offers XDP support for drivers that do not provide XDP native

### 8: Service chains

- eBPF programs can be connected to any physical/virtual NIC, any tunnel adapter
- eBPF programs can be chained together to create complex (and modular) services
    - enable to split complex function in multiple components
    - communication can happen through "tail calls"
    - although less efficient, eBPF programs can be connected through virtual adapters

### 9: Helpers

- Helpers are functions that are implemented natively in the Linux Kernel, which can be called (as an assembly function call) from the eBPF bytecode
- Used when:
    - implement complex processing that is impossible in eBPF
    - offer controlled acces to other portion of the linux kernel

Maps -> in fact, are not made with "plain" memory, but are structured according to different types (hash, array, etc)
Iteration with map is possible through helpers, such as:
- bpf_map_lookup_elem()
- bpf_map_update_elem()
- bpf_map_delete_elem()

### 10: Portable

BPF bytecode is hardware independent, hence it can be executed on any architecture

---

# Creating eBPF Programs

Licensing

- Kernel code in Linux has to be GPL
- Injected eBPF code may be non-GPL

If you do something, must share and show it

Polycube -> Define, implement and validate an architecture that enables the creation of fast, lightweight, dynamically loadable network functions running in the Linux kernel, exploiting the eBPF technology, which can be easily chained in order to create complex services

---

# BTF: BPF Type Format

BTF is a format designed to represent type information in the Linux kernel and eBPF programs

BTF describes arbitrary types through a graph of type kinds

- It is used to statically check user programs in kernel
- Also used by certain eBPF program types to allow direct in-kernel memory access (read-only still) without necessitating ad-hoc helpers
- It is used by eBPF loaders to parse eBPF programs and generate skeletons

# CO-RE: Compile Once, Run Everywhere

!!! note
BPF portability is the ability to write a BPF program that will successfully compile, pass kernel verification, and will work correctly across different kernel versions without the need to recompile it for each particual kernel

# SmartNICs

- General purpose CPU: can be used to offload eBPF (e.g., XDP) programs
- Additional hardware accelerators: can be used to delegate specific tasks to the NIC


In the differents classes professor Fulvio teached us a way to think of architectural design to avoid bottlenecks and have a good performance in high speed networks.
Think in huge networks that arrives packets every single moment, you must have a good architecture of the stack in order to fulfill the high demand, because every single packet has to be processed, and this cost cpu time.
What kind of decisions, what kind of architecture, what kind of things we should do to reduce at most bottlenecks, and to obtain a good performance of the applications and the servers.

---

## Questions

- What is XDP?
I found some definitions:

1) [Redhat developers page](https://developers.redhat.com/blog/2018/12/06/achieving-high-performance-low-latency-networking-with-xdp-part-1#xdp__from_zero_to_14_mpps) 
!!! note 
    This technology allows you to implement new networking features (and/or re-implement existing ones) via custom extended BPF (eBPF) programs attached to the kernel packet processing deep down the stack, killing the overhead of socket buffers (SKBs) management, reducing the per-packet memory management overhead, and allowing more-effective bulking. XDP eBPF programs have access to helpers for packet manipulation and packet forwarding, offering almost unlimited opportunity to change and extend the kernel behavior without the need to add new in-kernel code—and, while at it, reaching a higher possible processing speed. A modern driver with XDP support can easily handle more than 14 Mpps.

    XDP allows you to attach an eBPF program to a lower-level hook inside the kernel.

2) [Datadog blog page](https://www.datadoghq.com/blog/xdp-intro/)
!!! note
    XDP is a Linux networking feature that enables you to create high-performance packet-processing programs that run in the kernel. Built on extended Berkeley Packet Filter (eBPF), XDP provides a mechanism to process network packets earlier and faster than is possible through the kernel's native network stack.

    **Challenges with the traditional network stack:**

    The linux network stack is designed to be flexible and support many networking protocols and features, but the cost of this is high overhead. By default, packets got through a large number of steps before they can be passed to any application.

    What happend with a packet when it arrives at a NIC?
    1. The packet is transferred into a ring buffer in the kernel called rx_ring
    2. The packet is then copied to a instance of a data structure in the kernel network stack called an sk_buff, which stores the raw packet data and packet metadata. (This data structure provides a rich set of packet-processing features)
    3. The packet is directed to the appropriate packet handler

    NOTE: The sk_buff data structure type, is also known as a socket buffer or SKB. It is used to store information about the packet, such as its size, protocol, and other metadata.

    The high overhead into the native networking processing is particularly problematic for applications that require high performance.

    One way to improve the efficiency of packet processing, would be to process the packet before it gets copied to an sk_buff struct.

    **Packet flow in the kernel with XDP:**

    An XDP program is an eBPF based program that typically runs as a hook point in the NIC driver. Normally an XDP program operates on the rx_ring buffer before the packet gets copied to an sk_buff. (This design allows for XDP packet habdlers to run extremely early, and has the speed and safety of the eBPF programs)

    <figure markdown="span">
    ![Datadog explanation of XDP packet flow](../images/datadog-xdp-flow.png){ width="600" }
    <figcaption>Datadog explanation of XDP packet flow (source: Datadog blog page)</figcaption>
    </figure>

    Explanation: the packet arrive to the NIC, the packet is picked up by the NIC driver, in the driver we have an XDP hook that allows an XDP program to process the packet immediately in the eBPF virtual machine. The XDP program in the processing can **redirect** the packet to another NIC, or **re-transmitting** it out the same NIC, or **drop** the packet, or **pass** it to continue through to the network stack.

    **The mechanism of XDP programs:**
    XDP programs can run in a limited set of predefined actions and predefined execution modes.

    Some conditions before an XDP program runs:
    - An XDP program is attached to a specific NIC in a machine and can process incoming packets from that NIC only
    - An XDP program is visible only to incoming packets
    - The Linux kernel defines a struct called xdp_md that contains information about an incoming packet. The xdp_md struct is lightweight and optimized for fast packet-processing. You can use it to process and manipulate the packet in an XDP program

    **XDP return codes (XDP actions):** XDP programs use the return codes to determine the action the Linux kernel should perform on a network packet:

    - XDP_PASS: the packet should be passed up the traditional Linux network stack
    - XDP_DROP: the packet should be dropped
    - XDP_TX: the packet should be transmitted out of the same NIC through wich it was received
    - XDP_REDIRECT: the packet should be redirected to another NIC
    - XDP_ABORTED: XDP program return this code automatically when it encounters and error during execution

    **XDP execution modes:**

    - Offloaded (on the NIC): Some NICs (SmartNICs) offer the ability to completely oflload the XDP program from the CPU to the NIC itself. (This is the preferred mode, extremely fast)
    - Generic (in the traditional network stack): Some NIC drivers lack an integration with XDP, so the XDP program is loaded as a generic program that is handled by the Linux kernel's traditional network stack (performance will be slower)

    NOTE: XDP programs, like all other eBPF programs, can communicate with other eBPF programs or with the userspace through a concept called eBPF maps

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

### How does eBPF work in a server with several CPU cores?

My question comes from the case 4 of [Why shared memory?](#6-memory-for-stateful-processing): data shared between the same eBPF program, running on different CPU cores. If a server has 4 cores, does it work in parallel or sequentially?

**In one sentence:** in parallel between cores, but each single run is sequential and stays on one core.

eBPF does not create threads or decide which core to use. The program is like a function that the kernel calls, and it runs **on the core where the event happens**. The program is loaded only once, but if 4 events happen at the same time on 4 cores, there are 4 runs at the same time.

**Who distributes the packets?** With XDP, the NIC does it, using **RSS** (Receive Side Scaling):

```text
                      +--> RX queue 0 --> core 0 --> XDP program --+
                      +--> RX queue 1 --> core 1 --> XDP program --+
packets --> NIC (RSS) |                                            +--> same map
                      +--> RX queue 2 --> core 2 --> XDP program --+
                      +--> RX queue 3 --> core 3 --> XDP program --+
```

- The NIC calculates a hash of the packet headers (typically IPs and ports) to choose the queue, and each queue is normally handled by one core.
- Packets of the **same flow** go to the same queue, so they are processed in order.
- Different flows can be processed in parallel. But one very big flow uses only one core, even if the other 3 are free.

**The problem: race conditions**

The bytecode is stateless, so running it 4 times in parallel is not a problem. The problem is the map, because the 4 cores write to the same memory. For example, with a packet counter that has the value 10:

| Time | Core 0 | Core 1 | Value in the map |
|---|---|---|---|
| 1 | reads 10 | | 10 |
| 2 | | reads 10 | 10 |
| 3 | writes 11 | | 11 |
| 4 | | writes 11 | 11 |

There were 2 packets, but the counter increased only by 1.

**The solutions**

| Solution | How it works | When to use it |
|---|---|---|
| **Per-CPU map** | Each core has its own copy of the value, so nothing is shared. User space reads the 4 copies and adds them | Counters and statistics. It is the fastest, but uses more memory |
| **Atomic operation** | `__sync_fetch_and_add()` reads, adds and writes in one step | One shared number that must be the same for all the cores |
| **Spin lock** | `bpf_spin_lock()` makes the other cores wait | Several fields that must be updated together |

```c
// Wrong with a shared map: two cores can read the same value
*count += 1;

// Correct with a shared map
__sync_fetch_and_add(count, 1);

// With a per-CPU map, "*count += 1" is fine for a simple XDP counter,
// because each core has its own copy
```

This is the meaning of "when no per-CPU maps are used" in case 4: with a normal map the cores share the data (and we have to protect it), and with a per-CPU map they do not.

It is also related to the idea of avoiding bottlenecks: atomics and locks give a correct result, but the cores have to coordinate for the same memory, so adding more cores helps less. With per-CPU maps, each core works independently.

Sources: [eBPF concurrency](https://docs.ebpf.io/linux/concepts/concurrency/), [RSS in the kernel documentation](https://docs.kernel.org/networking/scaling.html), [array and per-CPU array maps](https://docs.kernel.org/bpf/map_array.html)
