# Software Packet Filtering

---

# Packet filtering concepts

A packet filter is a system that applies a boolean function to each incoming packet

Possible applications of packet filters

- Networking monitoring and analysis (e.g., Wireshark)
- Protocol demultiplexing in OS
- Application demultiplexing in OS
- Forwarding tables
- Firewalls
- Load balancer
- Traffic shaper

<figure markdown="span">
  ![App demultiplexing](../images/app-demultiplexing.png){ width="500" }
  <figcaption>(source: Software Networking course)</figcaption>
</figure>

<figure markdown="span">
  ![Selecting web traffic](../images/selecting-web-traffic.png){ width="500" }
  <figcaption>(source: Software Networking course)</figcaption>
</figure>

These images will be used in future labs

---

## Requirements of packet filters

- Flexibility: need to handle filters specified dynamically, at run-time, and to adapt dynamically to network data that comes with different format (e.g., ethernet vs Wifi)
- Secure and safe
- Efficiency: we cannot spend too much time per each packet, because the traffic may be huge
- We need to run several filters in parallel

## Special purpose virtual CPU

I remembered that professor talks about the importance of understand the architecture and how it is related all the components in this following picture:

<figure markdown="span">
  ![Special virtual cpu](../images/special-virtual-cpu.png){ width="400" }
  <figcaption>(source: Software Networking course)</figcaption>
</figure>

We must provide a safe mechanism for packet filtering, because if not it can access all kernel.
Virtual cpu specialized for filtering and handling packets, the instruction set is not complete, have only necessary instructions, not have a main memory only packet memory. Each packet that arrives replaces the old one in packet memory.

---

## Software architectures for packet filtering

<figure markdown="span">
  ![Capture architecture](../images/capture-architecture.png){ width="500" }
  <figcaption>(source: Software Networking course)</figcaption>
</figure>

I remember that we analyzed this architecture, and we understand that there are two main components, the kernel and user space, each one with specific functionalities and purpose. When a packet arrive to the NIC, it takes it and send it to a vCPU in the kernel space, this initialize many process, creates the kernel buffer and sends it to a user buffer in user level space. 

The network tap is like a buffer that receives the packets from the NIC and then delivers them to the packet capture components.
If packet satisfy the kernel filter, then is copied in a kernel buffer and later is copy in another user buffer.
The kernel buffer is a component that stores packets before delivering them to the application.
To pass of kernel to user space, we need to do a switch context, but this is a heavy operation, for that reason we store some packets in the kernel buffer and then makes the context switch between user -> kernel, with this we can copied several packets at once in user space.

The data structure used for the buffer is a Circular buffer, because is more memory efficient 

User buffer stores packets at the user-level, is important that enables the batch processing, to transfers multiple packets with a single call to the kernel, and reduce the number of kernel/user contexts switches.

The user level api exports useful functions to get access to the underlying packet capture framework, it provides acces to kernel-level functions and those functions are often mapped to IOCTL calls.

---

## Berkeley Packet Filter

<figure markdown="span">
  ![Berkeley Packet Filter](../images/bpf.png){ width="500" }
  <figcaption>(source: Software Networking course)</figcaption>
</figure>

Usually implemented in kernel space to implements early packet filtering, small (hold/store) buffers, and batch processing. It is stateless (memory is reset each time a new packet comes in).
It is coupled with the libpcap library in user space.

Libpcap/WinPcap is an userspace component that complement the BPF.

WinPcap (now nPcap) can be considered a porting of the entire BPF/libpcap architecture on Windows.
Adds some functionalities not available in libpcap/BPF.

<figure markdown="span">
  ![winpcap](../images/winpcap.png){ width="500" }
  <figcaption>(source: Software Networking course)</figcaption>
</figure>

The Netgroup Packet filter (NPF) implement the kernel portion of the capture stack, uses circular kernel buffers, the read/write with IOCTL primitives.

The major improvements of WinPcap are the JIT compiler that give us more performance, the optimization of the processing in the whole filtering stack, and the use of shared buffer instead of hold/store buffers.


---

## Concepts that I did not know

What is IOCTL?
