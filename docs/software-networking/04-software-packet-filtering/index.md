# Software Packet Filtering

A packet filter is a system that applies a boolean function to each incoming packet. These notes cover what packet filters need, the architecture used to capture packets in software, and two implementations: BPF and WinPcap.

---

## Packet filtering concepts

### Applications

Possible applications of packet filters:

- Network monitoring and analysis (e.g., Wireshark)
- Protocol demultiplexing in the OS
- Application demultiplexing in the OS
- Forwarding tables
- Firewalls
- Load balancers
- Traffic shapers

These images will be used in future labs:

<figure markdown="span">
  ![App demultiplexing](../images/app-demultiplexing.png){ width="500" }
  <figcaption>Application demultiplexing (source: Software Networking course)</figcaption>
</figure>

<figure markdown="span">
  ![Selecting web traffic](../images/selecting-web-traffic.png){ width="500" }
  <figcaption>Selecting web traffic (source: Software Networking course)</figcaption>
</figure>

### Requirements

- **Flexibility:** we need to handle filters specified dynamically, at run-time, and to adapt dynamically to network data that comes in different formats (e.g., Ethernet vs Wi-Fi).
- **Security and safety:** the filter must not be able to access the whole kernel.
- **Efficiency:** we cannot spend too much time on each packet, because the traffic may be huge.
- **Parallelism:** we need to run several filters in parallel.

### Special purpose virtual CPU

I remember that the professor talked about the importance of understanding the architecture and how all the components in the following picture are related:

<figure markdown="span">
  ![Special purpose virtual CPU](../images/special-virtual-cpu.png){ width="400" }
  <figcaption>Special purpose virtual CPU (source: Software Networking course)</figcaption>
</figure>

We must provide a safe mechanism for packet filtering, because otherwise the filter could access the whole kernel. The solution is a virtual CPU specialized in filtering and handling packets:

- The instruction set is not complete: it has only the necessary instructions.
- It does not have a main memory, only packet memory.
- Each packet that arrives replaces the old one in the packet memory.

---

## Software architecture for packet filtering

<figure markdown="span">
  ![Capture architecture](../images/capture-architecture.png){ width="500" }
  <figcaption>Typical packet capture architecture (source: Software Networking course)</figcaption>
</figure>

I remember that we analyzed this architecture, and we understood that there are two main parts, the kernel and the user space, each one with a specific functionality and purpose.

### The path of a packet

1. The packet arrives at the NIC.
2. The network tap receives it and delivers it to the packet capture components.
3. A vCPU in kernel space runs the filter on the packet.
4. If the packet satisfies the filter, it is copied into a kernel buffer.
5. Later, it is copied into a user buffer in user space.

### Components

- **Network tap:** it is like a buffer that receives the packets from the NIC and then delivers them to the packet capture components.
- **Kernel buffer:** stores packets before delivering them to the application. The data structure used is a circular buffer, because it is more memory efficient.
- **User buffer:** stores packets at user level. It is important because it enables batch processing.
- **User-level API:** exports useful functions to get access to the underlying packet capture framework. It provides access to kernel-level functions, and those functions are often mapped to IOCTL calls.

!!! info "Why batch processing?"
    To pass packets from kernel space to user space we need a context switch, but this is a heavy operation. For that reason, we store some packets in the kernel buffer first, and then copy several of them to user space at once. Transferring multiple packets with a single call to the kernel reduces the number of kernel/user context switches.

---

## Berkeley Packet Filter (BPF)

<figure markdown="span">
  ![Berkeley Packet Filter](../images/bpf.png){ width="500" }
  <figcaption>Berkeley Packet Filter (source: Software Networking course)</figcaption>
</figure>

- It is usually implemented in kernel space, and implements early packet filtering, small (hold/store) buffers, and batch processing.
- It is stateless: the memory is reset each time a new packet comes in.
- It is coupled with the libpcap library in user space. Libpcap/WinPcap is a user-space component that complements BPF.

---

## WinPcap

WinPcap (now Npcap) can be considered a port of the entire BPF/libpcap architecture to Windows. It adds some functionalities not available in libpcap/BPF.

<figure markdown="span">
  ![WinPcap](../images/winpcap.png){ width="500" }
  <figcaption>WinPcap architecture (source: Software Networking course)</figcaption>
</figure>

The Netgroup Packet Filter (NPF) implements the kernel portion of the capture stack. It uses circular kernel buffers, and read/write with IOCTL primitives.

The major improvements of WinPcap are:

- the JIT compiler, which gives us more performance (see [What is JIT?](../07-ebpf/index.md#what-is-jit))
- the optimization of the processing in the whole filtering stack
- the use of a shared (circular) buffer instead of hold/store buffers

---

## Key takeaways

- A packet filter says yes or no to each packet, and it has to be flexible, safe and fast.
- Filtering early, in the kernel, avoids copying packets that the application does not need.
- The filter runs in a virtual CPU, so it cannot access the whole kernel.
- Buffers and batch processing reduce the number of context switches, which are expensive.

## Open questions

- [ ] What is IOCTL?
- [ ] Does the special purpose virtual CPU have a main memory? My notes say no, but the picture shows a "Main memory (RAM)" block.

---

## Resources

- [eBPF class notes](../07-ebpf/index.md): the evolution of BPF
- [Pcap Programming](../05-pcap-programming/index.md): how to use libpcap
