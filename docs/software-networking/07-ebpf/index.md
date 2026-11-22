# Toward Flexible and Efficient In-Kernel Network Function Chaining with eBPF and Polycube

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

This is a really interesting and useful functionality because yod do not need a linux patch (it takes a lot of time), or add a kernel module to run your own code, you can inject it as part of the kernel.

Basically you:

create a new eBPF program -> inject it in the kernel -> uses the new function in the kernel

An example that we saw in class: eBPF is more generic that only for networking stack. For example, linux had a vulnerability, and cloudflare was exposed, they did not wait until a official Linux patch realex, with eBPF they could fix it.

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
- eBPF bytecide is stateless
- persistent data is saved in maps, which contain the state/configuration of a program

### 7: Multiple hook points for networking

Opens the possibility to implement network functions at different layers of the stack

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

WE ARE IN PAGE 37


---

eXpress Data Path (XDP)

- High performance hook point
    - Allows to run eBPF programs at the earliest networking driver stage
- Possible use cases
    - Early packet discard
    - Firewalling
    - Load balancing
    - Forwarding

XDP generic vs XDP Native

- XDP native: XDP support provided in the netwrok device driver; eBPf is called with "raw packet", before Linux creates the skb
- XDP generic: offers XDP support for drivers that do not provide XDP native

---



In the differents classes professor Fulvio teached us a way to think of architectural design to avoid bottlenecks and have a good performance in high speed networks.
Think in huge networks that arrives packets every single moment, you must have a good architecture of the stack in order to fulfill the high demand, because every single packet has to be processed, and this cost cpu time.
What kind of decisions, what kind of architecture, what kind of things we should do to reduce at most bottlenecks, and to obtain a good performance of the applications and the servers.