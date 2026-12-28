# Linux Network Stack

The Linux network stack is the part of the kernel that takes a packet from the NIC to the application. These notes cover the basics of the kernel, the journey of a received packet, and the tools that can act on it along the way.

---

## The Linux kernel

### Overall structure

Alongside the classes, I have understood the kernel as a program that runs behind the scenes in our devices and computers, and is composed of many subcomponents that make possible all the functionalities of the servers and computers in the world.

We need to know that in our operating systems there are two main spaces: the user space, where we as users can execute programs, and the kernel space, where the OS has functionalities for networking, file system, scheduling, among others, and acts as the bridge between the hardware and the user space. Something important about the kernel is that it is a secure and isolated space to execute OS functionalities, and our programs ask the kernel for these services through the system calls.

<figure markdown="span">
  ![Linux kernel architecture](../images/linux-kernel.png){ width="300" }
  <figcaption>Linux kernel architecture (source: Software Networking course)</figcaption>
</figure>

### Kernel and CPU cores

Kernel routines may run concurrently on multiple CPU cores.

Kernel code tends to be full of multi-threading synchronization primitives (spinlocks, mutexes, etc.).

When we are dealing with the kernel we must understand three types of interrupts:

- Exceptions: generated internally by the CPU to signal an event that needs handling

- Hardware interrupts: caused by an external device

- Software interrupts: caused by a pre-defined instruction to request some services from the kernel

Internally, they are handled by an interrupt table that has an index from 0 to 255, and each index corresponds to a specific interrupt.

### Interrupts and polling

Each interrupt is associated with an Interrupt Service Routine (ISR), which requires a context switch.

Polling could be a better option under heavy load: it continuously checks if the device has anything to say. But it wastes resources with low/medium load, because it relies on a "busy-polling" loop.

A mixed approach is the best option: it adaptively switches between interrupts and polling according to the actual workload.
This is used by NAPI (New API) in the Linux kernel.

---

## Overview of the network stack

Here I think we will focus more, because it is the core of networking in the Linux kernel.

<figure markdown="span">
  ![Linux Network Stack](../images/linux-network-stack.png){ width="600" }
  <figcaption>Linux Network Stack (source: Software Networking course)</figcaption>
</figure>

Class by class, we will be defining concepts, and learning how this works in the real world, and how I need to understand it for the projects and laboratories.

### Socket buffer

- Structure that keeps data and metadata of the packet during its journey in the network stack
- Objective: offer an efficient and uniform way for any kernel component to get access to the packet, its metadata (e.g., interface it was received from, timestamp when available) and the most useful fields (e.g., IP addresses, TCP/UDP ports)

!!! note
    It requires a "data normalization" phase to store all frames in the same format. This avoids different packet parsing in the kernel for frames coming from different link layers (e.g., Ethernet vs WiFi) or with different characteristics (e.g., VLAN-tagged frames).

- Every socket buffer is composed of two entities:
    - The `sk_buff` data structure storing metadata of the packet
    - A buffer where the data of the packet is stored

<figure markdown="span">
  ![The socket buffer](../images/socket-buffer.png){ width="300" }
  <figcaption>The socket buffer (source: Software Networking course)</figcaption>
</figure>

Socket buffers are usually organized in circular lists to be queued and processed in batches.

The `sk_buff` structure contains several fields, which are related to different network layers:

```c
struct sk_buff {
  …
  struct net_device *dev; // The input or output device
  ktime_t tstamp; // The timestamp of reception
  __be16 protocol; // The L3 protocol of the packet
  __u16 transport_header; // Offsets (positions) of the various headers in the buffer
  __u16 network_header;
  __u16 mac_header;
  …
}
```

---

## The journey of a received packet

### 1. The NIC receives the packet

- Upon initialization, the device driver allocates memory areas to be used to exchange packets with the NIC.
- The NIC transfers one or more packets into the buffer using DMA and signals the presence of new data with an interrupt.
- The hardware interrupt handler registered by the driver handles the event.

<figure markdown="span">
  ![Transferring packets](../images/packets-nic.png){ width="300" }
  <figcaption>Transferring packets (source: Software Networking course)</figcaption>
</figure>

### 2. Scheduling the softirq

- A structure of type `napi_struct` is used to schedule a packet processing task
- A structure of type `softnet_data` is responsible for handling per-CPU RX and TX software queues
- The `__napi_schedule()` method:
    - Appends the `napi_struct` of the current device to the `poll_list` of the `softnet_data` structure of the local CPU
    - Schedules the execution of a softirq of type `NET_RX_SOFTIRQ`

### 3. Receive softirq execution

- The `net_rx_action()` method executes softirqs of type `NET_RX_SOFTIRQ`

### 4. The driver poll method

- Identifies the next descriptor in the RX ring
- If the device supports XDP (eXpress Data Path) and there is an eBPF program attached to the device, executes it
- Allocates a new socket buffer for the packet
- Copies additional metadata provided by the NIC into the skb
- Executes the `eth_type_trans()` method to determine L2 features of the packet
- Sends the skb to the upper layer of the network stack
- Iterates until there are no more packet descriptors or the budget of the device has been consumed

### 5. The `netif_receive_skb()` function

- If enabled, applies RPS (Receive Packet Steering)
- Optionally timestamps the packet if required by upper layers and not already timestamped
- Executes an XDP generic eBPF program if present
- Handles Traffic Control (TC)
- Delivers the packet to the appropriate L3 protocol handler with `deliver_skb()`

#### Traffic Control

- System used to handle QoS through packet scheduling
- Composed of a rich set of queueing disciplines and packet classifiers
- A queueing discipline defines the algorithm used to enqueue and dequeue packets

### 6. IPv4 packet reception

- The `ip_rcv()` function is the handler for the IPv4 protocol, and it executes the PRE_ROUTING Netfilter hook
- `ip_rcv_finish()` is in charge of finding the destination of the packet
- The `ip_forward()` function forwards the packet executing the FORWARD and POST_ROUTING Netfilter hooks
- The `ip_local_deliver()` function executes the LOCAL_IN Netfilter hook and delivers the packet to the corresponding L4 handler

---

## Netfilter and iptables

### Netfilter

The Netfilter subsystem is a component of the kernel that allows you to intercept and mangle packets that flow through the network stack.

Supported operations include:

- Packet filtering
- Packet capture
- NAT
- Connection tracking

Netfilter works in L3, and it has 5 hooks (points in the stack where it can act on the packets): PRE_ROUTING, LOCAL_IN, FORWARD, LOCAL_OUT and POST_ROUTING.

### iptables

- iptables is a userspace program that can be used to push IP packet filter rules on the built-in Linux kernel firewall, which is implemented as a set of different Netfilter modules
- This tool must be executed as root and allows the system administrator to define tables containing chains of rules that can be applied to network packets
- This tool allows you to use the Linux kernel as a firewall, as a NAT, or as a load balancer

### iptables chains

There are three different paths (chains) in the Linux kernel where we can push Netfilter rules:

- input
- output
- forward

These are the chains of the `filter` table. The `nat` and `mangle` tables also use the prerouting and postrouting chains, so in total the chains match the 5 Netfilter hooks.

<figure markdown="span">
  ![Network tools](../images/network-tools.png){ width="500" }
  <figcaption>Network tools (source: Software Networking course)</figcaption>
</figure>

---

## Answers to my questions

There are some concepts that I did not really understand, so I searched for them to try to learn them, or at least know the reason and the functionality of why they exist in the kernel.

!!! info
    The definitions of this section were written by Claude, except for tcpdump.

### What is livelock?

**In one sentence:** the system is very busy all the time, but it does not make any real progress.

In networking this is called **receive livelock**. If every received packet generates an interrupt, under heavy load the CPU spends all its time handling the interrupts of the new packets, and never has time to process the packets that are already in memory and deliver them to the applications. The CPU is at 100%, but the useful work (packets delivered) drops to almost zero.

This is the problem that NAPI solves.

### What is NAPI?

**NAPI** (New API) is the mixed approach described in [Interrupts and polling](#interrupts-and-polling):

1. The first packet generates an interrupt.
2. The driver disables the interrupts of the NIC and schedules a poll (step 2 of the journey of the packet).
3. The kernel processes the packets in batches with polling, up to a limit (the *budget*), so one NIC cannot use all the CPU.
4. When there are no more packets, the interrupts are enabled again.

So, with low traffic it works with interrupts (no wasted CPU), and with high traffic it works with polling (no livelock).

### What is skb allocation?

It is the moment when the kernel reserves memory for a new socket buffer: the `sk_buff` structure and the buffer for the data of the packet. It happens in the driver poll method (step 4), once **for every packet**.

It is important because it is one of the most expensive operations of the Linux network stack: allocating and initializing memory for millions of packets per second takes a lot of CPU time and cache (the `sk_buff` structure alone is more than 200 bytes). This is why the fastest solutions try to avoid it: XDP runs **before** the skb allocation, and DPDK uses buffers that are allocated only once, at the beginning.

### What is eBPF/XDP?

**eBPF** is a technology that allows us to load small programs into the kernel while it is running, without changing the kernel source code or loading kernel modules. Before running, each program is checked by the **verifier**, to make sure that it is safe and cannot crash the kernel.

**XDP** (eXpress Data Path) is a hook where an eBPF program can run **inside the driver**, as soon as the packet arrives, and **before** the skb is allocated. It is the earliest point where we can process a packet in Linux, so it is very fast.

The XDP program reads the raw packet and returns an action:

| Action | What happens to the packet |
|---|---|
| `XDP_PASS` | It continues to the normal network stack |
| `XDP_DROP` | It is discarded immediately |
| `XDP_TX` | It is sent back out of the same NIC |
| `XDP_REDIRECT` | It is sent to another NIC, CPU or socket |

It is used for things like dropping DDoS traffic or load balancing. If the driver does not support XDP, there is a slower version, the **generic XDP**, which runs after the skb is allocated (step 5).

### What is eBPF/TC?

It is an eBPF program attached to the **Traffic Control** hook, instead of the XDP hook. The differences with XDP are:

| | XDP | TC |
|---|---|---|
| Where it runs | In the driver (step 4) | In `netif_receive_skb()` (step 5) |
| skb already allocated? | No, it works on the raw packet | Yes, it has the `sk_buff` and its metadata |
| Direction | Only received packets (ingress) | Received **and** sent packets (ingress and egress) |
| Speed | Faster | A bit slower |

TC is a good option when we need the metadata of the skb or when we want to process the packets that leave the machine. For example, Cilium (the Kubernetes network plugin) uses eBPF programs on both XDP and TC.

### What is DPDK?

**DPDK** (Data Plane Development Kit) is a set of libraries and drivers to process packets very fast **in user space**, completely bypassing the kernel network stack (*kernel bypass*).

How it gets its speed:

- **Poll mode drivers**: there are no interrupts. One or more CPU cores are dedicated to checking the NIC all the time (busy polling).
- **Pre-allocated buffers**: the memory for the packets is allocated only once, at the beginning, so there is no skb allocation per packet.
- **Batches and huge pages**: packets are processed in groups, and the memory is organized to make good use of the cache.

The price to pay:

- The dedicated cores are always at 100%, even when there is no traffic.
- The NIC is taken away from the kernel, so the normal kernel tools (iptables, tcpdump, the TCP/IP stack...) do not work on it. The application has to implement what it needs.

XDP was created as a middle point: high performance, but staying inside the kernel and keeping all its tools.

### What is tcpdump?

tcpdump is a command line packet capture utility. It is very useful to analyze the network when you don't have a desktop environment.
It allows you to apply a chain of filters to the capture, display it directly on your command line, or create a .pcap file that can then be analyzed using a graphical interface tool like Wireshark.

In tcpdump it is possible to make a capture on different interfaces. The interface must be specified using the option `-i`.

It is also possible to capture all the packets going to or from a particular subnet using the `net` filter, or select the packets from and to a specific host with the `host` filter.

```bash
sudo tcpdump -i eth0                         # capture on one interface
sudo tcpdump -i eth0 host 10.0.0.5           # only packets from/to one host
sudo tcpdump -i any net 192.168.1.0/24       # only packets from/to a subnet
sudo tcpdump -i eth0 -w capture.pcap         # save to a file for Wireshark
```

!!! tip "Where tcpdump sees the packets"
    tcpdump receives a copy of each packet in `netif_receive_skb()` (step 5), before TC and Netfilter. So it sees the packets that iptables will drop, but it does **not** see the packets dropped by an XDP program, because XDP runs before.

---

## Key takeaways

Honestly, I felt a little lost with these new topics, but by trying to define them and reading them again and again, something stays in my mind, and I know that after some days, if I come back to these topics, I will be better able to understand them.

So, we saw the Linux Network Stack, and basically it is like a pipeline of many steps and phases.

We can divide the stack into 4 phases (L2, L3, L4, and userspace), and in each phase there are different tasks, processes or functions that you can use, define, analyze, and update in order to work as you want, or as you need for your use case.

I understand everything starts when a packet arrives through the NIC. At this point, with XDP, we can make some modifications or read the raw packets, before the OS notices that a packet has arrived.

After processing it or not, internal operations start to be executed: the packet becomes something more structured when we create a socket buffer (`sk_buff`), which contains data and metadata that describe the information inside the packet. We must allocate memory for each socket buffer, and we can also apply some filters with TC if needed. All this happens in L2.

In L3 we can apply Netfilter operations (for example, with iptables), and in L4 we connect with the userspace through the sockets, where the packet reaches our application.

So, I noticed that we can do really interesting things to protect our applications, because with any packet that arrives at the NIC of our servers, we can do many things before it reaches the application itself.
It needs to pass through the different network layers, the filters we defined, and many other functionalities that I will be learning.

## Open questions

- [x] [What is livelock?](#what-is-livelock)
- [x] [What is NAPI?](#what-is-napi)
- [x] [What is skb allocation?](#what-is-skb-allocation)
- [x] [What is eBPF/XDP?](#what-is-ebpfxdp)
- [x] [What is eBPF/TC?](#what-is-ebpftc)
- [x] [What is DPDK?](#what-is-dpdk)
- [x] [What is tcpdump?](#what-is-tcpdump)

---

## Resources

- [Software Packet Filtering](../04-software-packet-filtering/index.md): how packets are captured and filtered
- [Pcap Programming](../05-pcap-programming/index.md): tcpdump options and libpcap
- [eBPF class notes](../07-ebpf/index.md): more details about eBPF and XDP
