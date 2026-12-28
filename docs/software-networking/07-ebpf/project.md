# eBPF and io_uring Project

In this section I document, step by step, the complete process of taking on a project (proposed by my professors in the Software Networking course at Politecnico di Torino) without any previous knowledge of the technology, while I learn about eBPF.

---

## Overview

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

### Environment

- Kernel version: v7.1
- Linux distributions: Arch Linux, Ubuntu 26.04

---

## Motivation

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
    - [ ] Learn how to use, edit and compile eBPF programs
    - [ ] Write and load a first eBPF program
    - [ ] Read about [bpftool](https://github.com/libbpf/bpftool)
- [ ] io_uring basics
- [ ] The new kfuncs (Linux 7.1)
- [ ] Sample applications
- [ ] In-kernel web server

---

## Progress log

### 2026-11-07

- Started documenting the project and why I chose it.
- Created the structure of the project and planned how I will work on it.
- Read the project description carefully and broke it down into smaller tasks, to go step by step.

### 2026-12-18

- Found some important links to documentation and learning material.
- Started the tutorials by Teodor Janez Podobnik: [My first eBPF program](#my-first-ebpf-program).

### 2026-12-19

- Learned how to store data in the kernel: [eBPF maps](#ebpf-maps).

### 2026-12-21

- Learned how to inspect and monitor eBPF programs: [bpftool and bpftop](#bpftool-and-bpftop).

### 2026-12-23

- Learned why the kernel can run eBPF programs safely: [The eBPF verifier](#the-ebpf-verifier).

### 2026-12-28

- Tested what I know about the basics: [eBPF challenges](#ebpf-challenges).

---

## Learning notes

I found some tutorials to learn eBPF, so I will read every one and take some notes. They are by Teodor Janez Podobnik, who also shares the repository in which he worked: [ebpf-hello-world](https://github.com/dorkamotorka/ebpf-hello-world).

### My first eBPF program

**Date:** 2026-12-18 · **Source:** [From Zero to Your First eBPF Program](https://labs.iximiuz.com/tutorials/my-first-ebpf-program-5120140e)

**Goal:** see the important parts of an eBPF program, understand how eBPF hooks into and runs in the kernel, and get familiar with the workflow and core concepts.

Every eBPF application has two parts:

- **User-space program:** loads the kernel-space program and attaches it to the desired tracepoint in the kernel.
- **Kernel-space program:** runs inside the kernel once the tracepoint is hit.

At a high level, an eBPF program needs access to kernel context and data structures to do anything meaningful.

In this first example, the user and kernel programs aren't communicating with each other yet: they would need a buffer to exchange data. BPF maps provide generic storage of different types for sharing data between kernel and user space. Several of the map types exist to support specific BPF helpers that perform actions based on the map contents. The maps are accessed from BPF programs via BPF helpers.

For now, every time a process runs on the system, our eBPF program captures the event and executes:

```c
SEC("tracepoint/syscalls/sys_enter_execve")
int handle_execve_tp(struct trace_event_raw_sys_enter *ctx) {
    bpf_printk("Hello world");
    return 0;
}
```

### eBPF maps

**Date:** 2026-12-19 · **Source:** [Storing Data in eBPF: Your First eBPF Map](https://labs.iximiuz.com/tutorials/ebpf-maps-tutorial-3efd4617)

**Goal:** learn how to store and update data inside the kernel, using an eBPF map to store a counter that tracks how many times specific binary executables are triggered.

#### Map types

To store state in an eBPF kernel program, there are several eBPF map types:

- **Hash map:** a generic key/value store.
- **Array map:** similar to a hash map, but the key is always a 32-bit unsigned integer.
- **Per-CPU hash/array map:** same as a hash (or array) map, but each CPU gets its own copy of it.
- **LRU hash map:** a hash map with a Least Recently Used eviction policy, which automatically removes old entries when it is full.
- **Ring buffer:** used for passing kernel event data from kernel space to user space.

#### Map helpers

- `bpf_map_lookup_elem(map, key)`: looks up an element in the map by key and returns a pointer to the value in kernel space if it exists, or `NULL` if not found.
- `bpf_map_update_elem(map, key, value, flags)`: inserts or updates a map entry. The `flags` parameter controls the update behavior:
    - `BPF_ANY`: create new or update existing.
    - `BPF_NOEXIST`: create only if the key doesn't exist.
    - `BPF_EXIST`: update only if the key exists.
- `bpf_map_delete_elem(map, key)`: deletes the map entry.
- `bpf_map_lookup_and_delete_elem(map, key)`: looks up the entry and deletes it right after.
- `bpf_map_push_elem(map, value, flags)`: pushes an element into Queue, Stack and Bloom filter maps.
- `bpf_map_pop_elem(map, value_out)`: pops (removes) an element from Queue and Stack maps.
- `bpf_map_peek_elem(map, value_out)`: retrieves the top element from Queue, Stack and Bloom filter maps without removing it.

#### Inspecting a map

```bash
# List all the eBPF maps loaded on the system
sudo bpftool map list

# Print the content of a map (update the ID according to your output)
sudo bpftool map dump id 303
```

#### Global data

In eBPF, things work differently compared to normal C programs:

- There's no heap (so you can't just `malloc` memory).
- You only have a small stack and some pointers into kernel space.

To work around this, array maps are automatically created (during eBPF program loading) as storage for global data.

### bpftool and bpftop

**Date:** 2026-12-21 · **Source:** [Inspecting and Monitoring eBPF Applications](https://labs.iximiuz.com/tutorials/inspecting-ebpf-using-bpftool-43dfa319)

**Goal:** learn how to inspect eBPF programs and maps loaded into the kernel with bpftool, and explore bpftop, a top-like interface to monitor eBPF program activity in real time.

- **bpftool:** a tool for inspecting eBPF applications.
- **bpftop:** a tool for monitoring eBPF applications.

Most bpftool operations interact directly with the kernel. Loading, attaching, or inspecting eBPF programs and maps requires privileged access to kernel resources.

!!! info "eBPF in the CNCF ecosystem"
    One thing I noticed is how eBPF is related to other CNCF open source projects such as Cilium: an open source, cloud native solution for providing, securing, and observing network connectivity between workloads, fueled by the revolutionary kernel technology eBPF.

#### Listing and inspecting programs

```bash
sudo bpftool prog list
```

What is the difference between a loaded and an attached eBPF program?

- **Loaded:** it has been verified and accepted into the kernel, but it isn't active yet.
- **Attached:** it is bound to a specific hook and becomes active, meaning the kernel will actually run it when that event occurs.

#### Listing and managing maps

```bash
# Show all the eBPF maps loaded into the kernel
sudo bpftool map list

# Dump the content of a map
sudo bpftool map dump id <ID>
```

#### Debugging and tracing

```bash
# Print the eBPF kernel program logs
sudo cat /sys/kernel/debug/tracing/trace_pipe

# Do the same with bpftool
sudo bpftool prog trace
```

#### Generating the vmlinux.h file

To access the kernel context and data structures at a high level, we can generate the header `vmlinux.h`, which contains the kernel's type information (structs, enums, typedefs, function prototypes, etc.):

```bash
bpftool btf dump file /sys/kernel/btf/vmlinux format c > vmlinux.h
```

#### Listing available eBPF features

```bash
# Check the eBPF features supported by your kernel
sudo bpftool feature probe kernel
```

This command is especially useful when developing programs across different distributions or kernel versions, since not every feature is always enabled or available.

#### Monitoring eBPF applications

When you're running multiple eBPF programs in the kernel, it's not always directly obvious what they're doing or how much impact they're having on the system. That's where bpftop (developed by Netflix) comes in: a top-like tool for eBPF that lets you monitor your programs.

```bash
sudo bpftop
```

!!! note
    bpftop enables global eBPF runtime stats via `BPF_ENABLE_STATS` (disabled by default). The per-run monitoring (timestamps, counters/atomics) adds overhead and can hurt throughput/latency, especially at high rates, so it should be used only for debugging or profiling during development.

### The eBPF verifier

**Date:** 2026-12-23 · **Source:** [eBPF Verifier: Why the Kernel Can Safely Run eBPF Programs](https://labs.iximiuz.com/tutorials/ebpf-verifier-3bd2e199)

**Goal:** understand how the verifier makes sure that an eBPF program is safe to run.

Safe execution is one of the biggest advantages of eBPF programs compared to traditional kernel modules.

To achieve this, the verifier checks every possible execution path and validates that each instruction is safe:

- Validating helper functions
- Validating helper function arguments
- Checking the license (GPL-compatible license)
- Checking memory access (the program reads and writes only the memory allowed)
- Checking pointers before dereferencing them
- Accessing context
- Running to completion (the program will not run forever)
- Loops (cannot cause infinite execution)
- Checking the return code
- Invalid instructions
- Unreachable instructions

#### Checking the license

When an eBPF program is loaded into the kernel, the verifier inspects which helper functions it uses. You can determine this for each helper function by checking the Linux kernel source for the corresponding `<helper-function>_proto` struct definition.

```c
// Use this line
char _license[] SEC("license") = "GPL";
```

#### Checking pointers before dereferencing them

Always check pointers before dereferencing them (you can do it with an `if` statement).

#### Running to completion and complexity limit

Make sure the program runs to completion in a relatively short amount of time.

!!! tip "Debugging verifier errors"
    In Teodor's experience, the easiest way to debug verifier errors is using a combination of the `bpf_printk()` function and commenting/uncommenting lines of code to determine the cause of the error.

### eBPF challenges

**Date:** 2026-12-28 · **Source:** [Challenges of eBPF](https://labs.iximiuz.com/skill-paths/ebpf-beginner-skill-path-aa16c6e8#ebpf-beginner-challenge)

**Goal:** check our knowledge about the basics of eBPF by means of challenges.

1. **Find the error in the program.** The code did not have the GPL license line in the C file:

    ```c
    char _license[] SEC("license") = "GPL";
    ```

2. **Find the eBPF program ID.** You can easily identify it from the output of:

    ```bash
    sudo bpftool prog list
    ```

3. **Find the UID of the user who loaded the program:**

    ```bash
    sudo bpftool prog show id <ID> --pretty
    ```

4. **Find the ID of the map used in the eBPF program:**

    ```bash
    sudo bpftool map list
    ```

---

## Glossary

| Term | Meaning |
|---|---|
| **Attached program** | A program bound to a specific hook, so the kernel runs it when that event occurs. |
| **bpftool** | Tool for inspecting eBPF programs and maps. |
| **bpftop** | Top-like tool for monitoring eBPF programs in real time. |
| **Helper** | Kernel function that an eBPF program can call, for example to access a map. |
| **Loaded program** | A program verified and accepted into the kernel, but not active yet. |
| **Map** | Generic storage for sharing data between kernel and user space. |
| **Verifier** | Checks every possible execution path of a program to make sure it is safe to run. |
| **vmlinux.h** | Generated header that contains the kernel's type information. |

---

## Resources

- [eBPF documentation](https://docs.ebpf.io/)
- [Code examples from Liz Rice's Learning eBPF book](https://github.com/lizrice/learning-ebpf)
