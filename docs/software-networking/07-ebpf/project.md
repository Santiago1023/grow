# eBPF and io_uring Project

---

In this section I document, step by step, the complete process of taking on a project (proposed by my professors in the Software Networking course at Politecnico di Torino) without any previous knowledge of the technology, while I learn about eBPF.


---
!!! abstract "Understanding the New eBPF and io_uring Integration for In-Kernel I/O Offload"
    **Context**

    eBPF and io_uring are two of the most influential additions to the Linux kernel for networking.

    - eBPF marks a generational shift, making the kernel programmable and allowing custom network functions to be offloaded and run directly in kernel space.

    - io_uring rethinks asynchronous I/O, offering better performance and a more usable interface than traditional APIs.

    **Problem**

    Although the two technologies are closely related in spirit, they have so far developed mostly independently, with few opportunities to combine them. Linux 7.1 changes this by introducing two eBPF kfuncs that bridge the gap and open the door to new use cases.

    **Purpose**

    - The student will first build a solid understanding of both eBPF and io_uring and of the role each plays in modern high-performance software. Building on this foundation, the student will study the new kfuncs in depth and develop sample applications that demonstrate the capabilities they unlock, such as generating and terminating traffic directly from eBPF or accessing the file system from eBPF programs. 

    - The project will possibly culminate in one or more higher-level applications that showcase the integration end to end, for example a web server that runs entirely within the kernel.

    **Student:** Santiago Bedoya Diaz. **Tutors:** Davide Miola, Fulvio Risso

---
## Why I chose this project

This project is really special to me. I have been thinking about how fear stops us from making decisions and taking risks with projects, opportunities, and things that could change our lives. I chose this project for many reasons:

- I want to see how far I can go when I am fully focused and ready to get involved and dive deep into hard topics.

- I want to start something and see it through to the end, to have the satisfaction and the experience of taking a technology I know nothing about, and being able to learn it, understand it, and speak about it with confidence and authority.

- I would like to do my thesis with Professor Fulvio.

- I am one of the CNCF Medellin group leaders, and I want to be involved in Cloud Native and CNCF topics, technologies and projects, to teach and talk with community members about them.

I am starting this project from scratch, so let's see where I am in a few months! :)

---

## Roadmap

- [ ] eBPF basics
    - [ ] What is eBPF and how it runs in the kernel
    - [ ] Write and load a first eBPF program
- [ ] io_uring basics
- [ ] The new kfuncs (Linux 7.1)
- [ ] Sample applications
- [ ] In-kernel web server

## Progress log

### 2026-11-07

- Started documenting the project and why I chose it.
- Created the structure of the project and planned how I will work on it.
- Read the project description carefully and broke it down into smaller tasks, to go step by step. 

### 2026-12-18

- Found some important links of documentation and material learning


## Glossary

### 2026-12-18

I found some tutorials to learn eBPF, so I will read every one and take some notes, let's start with this laboratory by Teodor Janez Podobnik: 
[From Zero to Your First eBPF Program](https://labs.iximiuz.com/tutorials/my-first-ebpf-program-5120140e)
Goal: See the important parts of a eBPF code, to understand how eBPF hooks and runs in the kernel. The goal is to get familiar with the workflow and core concepts.

Every eBPF application has two parts:

- User-space program: loads the kernel-space program and attaches it to the desired tracepoint in the kernel.
- Kernel-space program: runs inside the kernel once the tracepoint is hit.

At a high level, your eBPF program needs access to kernel context and data structures to do anything meaningful

user and kernel programs aren’t communicating with each other yet — they would need a buffer to exchange data.

BPF ‘maps’ provide generic storage of different types for sharing data between kernel and user space.
Several of the map types exist to support specific BPF helpers that perform actions based on the map contents. The maps are accessed from BPF programs via BPF helpers.

For now, every time a process runs on the system, our eBPF program does capture the event and executes:

```c
SEC("tracepoint/syscalls/sys_enter_execve")
int handle_execve_tp(struct trace_event_raw_sys_enter *ctx) {
    bpf_printk("Hello world");
    return 0;
}
```


HOMEWORK: read about [bpftool](https://github.com/libbpf/bpftool)

### 2026-12-19

[Storing Data in eBPF: Your First eBPF Map](https://labs.iximiuz.com/tutorials/ebpf-maps-tutorial-3efd4617)
We will learn how to store and update data inside the kernel.
Through a simple example, you’ll learn to use an eBPF map to store a counter that tracks how many times specific binary executables are triggered.

To sotre a state in eBPF kernel program, there are several eBPF Map types:
- Hash map: a generic key/value
- Array map: similar to hash map, but key is always 32-bit unsigned integer
- Per-CPU Hash/Array map: same as hash (and array) map, but each CPU gets its own copy of it
- LRU Hash map: a hash map with Least Recently Used eviction policy, automatically removing old entries after being full
- Ring buffer: used for passing kernel events data from kernel space to user space

eBPF map helpers

- bpf_map_lookup_elem(map, key) - Looks up an element in the map by key and returns a pointer to the value in kernel space if it exists, or NULL if not found.
- bpf_map_update_elem(map, key, value, flags) - Inserts or updates a map entry. The flags parameter controls the update behavior:
    - BPF_ANY: create new or update existing
    - BPF_NOEXIST: create only if key doesn’t exist
    - BPF_EXIST: update only if key exists
- bpf_map_delete_elem(map, key) for deleting the map entry
- bpf_map_lookup_and_delete_elem(map, key) for looking up and deleting the entry right after
- bpf_map_push_elem(map, value, flags) for pushing an element into a Queue, Stack and Bloom filter eBPF Maps.
- bpf_map_pop_elem(map, value_out) for popping (removing) an element from a Queue and Stack eBPF Maps.
- bpf_map_peek_elem(map, value_out) for retrieving the top element from a Queue, Stack and Bloom filter eBPF Maps without removing it

Inspecting the eBPF Map

´´´c

// list all the eBPF maps loaded on the system
sudo bpftool map list

// print the content of the maps
sudo bpftool map dump id 303 # Update the ID according to your output

´´´

In eBPF, things work differently compared to normal C programs:

There’s no heap (so you can’t just malloc memory).
You only have a small stack and some pointers into kernel space.

To work around this, array maps are automatically created (during eBPF program loading) as a storage for global data


### 2026-12-21

[Inspecting and Monitoring eBPF Applications](https://labs.iximiuz.com/tutorials/inspecting-ebpf-using-bpftool-43dfa319)
'''
Goal of the laboratory:
In this tutorial I will learn how to inspect eBPF programs and maps loaded into the kernel with bpftool. We’ll also explore bpftop, a top-like interface that lets you monitor eBPF program activity in real time.
'''

One thing that I notices is good to see how eBPF is related with some others CNCF open source projects such as Cilium that is an open source, cloud native solution for providing, securing, and observing network connectivity between workloads, fueled by the revolutionary Kernel technology eBPF.

bpftool -> a tool for inspecting eBPF Applications
bpftop -> a tool for monitoring eBPF Applications

Most bpftool operations interact directly with the kernel. Loading, attaching, or inspecting eBPF programs and maps requires privileged access to kernel resources.

Some use cases of bpftool:

- Listing and inspecting eBPF programs

sudo bpftool prog list

What is the difference between loaded and attached eBPF program?

An eBPF program is loaded when it has been verified and accepted into the kernel, but it isn’t yet active

A program becomes active and attached when it is bound to a specific hook, meaning the kernel will actually run it when that event occurs

- Listing and Managing eBPF Maps

sudo bpftool map list   # shows all eBPF Maps loaded into the kernel

sudo bpftool map dump id _  # dump maps content

- Debugging and Tracing

sudo cat /sys/kernel/debug/tracing/trace_pipe   # print the eBPF kernel program logs

sudo bpftool prog trace     # do the same

- Generating the vmlinux.h File

To access to the kernel context and data structures at a high level, we can run

bpftool btf dump file /sys/kernel/btf/vmlinux format c > vmlinux.h      # the header vmlinux.h can be generated, and contains the kernel's type information(structs, enums, typedefs, function prototypes, etc)

- Listing Available eBPF Features

sudo bpftool feature probe kernel   # check the eBPF features supported by your kernel

This command is especially useful when developing programs across different distributions or kernel versions, since not every feature is always enabled or available.

- Monitoring eBPF Applications

When you’re running multiple eBPF programs in the kernel, it’s not always directly obvious what they’re doing or how much impact they’re having on the system. That’s where bpftop (developed by Netflix) comes in—a top-like tool for eBPF that lets you monitor your programs.

sudo bpftop

''' Note
💡 bpftop enables global eBPF runtime stats via BPF_ENABLE_STATS (disabled by default). The per-run monitoring (timestamps, counters/atomics) adds overhead and can hurt throughput/latency—especially at high rates—so it's should be used only for debugging or profiling during development.

### 2026-12-23

[eBPF Verifier: Why the Kernel Can Safely Run eBPF Programs](https://labs.iximiuz.com/tutorials/ebpf-verifier-3bd2e199)

Safe execution is one of the biggest advantages of eBPF programs compared to traditional kernel modules

To achieve this, the verifier checks every possible execution path, and validate each instruction is safe:

- Validating helper functions
- Validating helper function arguments
- Checking the license (GPL-compatible license)
- Checking memory acces (program read and write only the memory allowed)
- Checking pointers before deferencing them
- Acessing context
- Running to completion (the program will not run forever)
- Loops (cannot cause infinite execution)
- Checking the return code
- Invalid instructions
- Unreachable instructions

- Checking the License:

When an eBPF program is loaded into the kernel, the verifier inspects which helper functions it uses.
You can determine this for each helper function by checking the Linux kernel source for corresponding <helper-function>_proto struct definition.

'''c
// Use this line
char _license[] SEC("license") = "GPL";
'''

- Checking Pointers Before Dereferencing Them:



Teodor shares the repository in which he worked [ebpf-hello-world](https://github.com/dorkamotorka/ebpf-hello-world)


## Resources

- [eBPF documentation](https://docs.ebpf.io/)
- [Code examples from Liz Rice's Learning eBPF book](https://github.com/lizrice/learning-ebpf)


## a good start

v7.1 kernel version
arch linux
ubuntu 26.4

- learn how to use, compile, edit
- learn what eBPF is
- writing eBPF programs and load to the kernel