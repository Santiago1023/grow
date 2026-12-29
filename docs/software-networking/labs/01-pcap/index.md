# Lab 1 - Parsing packets with libpcap

In this laboratory the professor gave us some tasks to write a C program with libpcap, which parses the incoming raw packets and extracts some basic information about the protocols inside them.

The original lab has three steps. Here I cover step 1: parsing the Ethernet, IP, TCP and UDP headers.

---

## Goal

- Understand the different layers inside each packet, and how to obtain each protocol.
- Know how pointers work, and use the correct data structures to parse the packets properly.
- Print one line per packet with this information:

```text
timestamp  MAC_src -> MAC_dst  IP_src -> IP_dst  Protocol  PORT_src -> PORT_dst
```

## Setup

We need a C compiler and the development files of libpcap (on Windows, the capture library is Npcap):

```bash
sudo apt install gcc libpcap-dev
```

Compile and run the program. Capturing packets requires administrative privileges:

```bash
gcc pcap_skeleton.c -lpcap -o pcap_skeleton
sudo ./pcap_skeleton eth0
```

Generate some TCP traffic to test the program, from another terminal on the same machine:

```bash
curl www.cnn.com/weather
```

---

## Concepts

### What is `pcap_t`?

`pcap_t` is an **opaque handle**, which means you're not supposed to look inside it. It's the "capture session" object that libpcap gives you, a bit like how `FILE *` works with `fopen()`:

```c
FILE   *f  = fopen("file.txt", "r");        // handle to a file
pcap_t *ad = pcap_open_live("eth0", ...);   // handle to a capture session
```

Inside libpcap (in `pcap-int.h`, which is not a public header) it holds things like:

- the OS socket or file descriptor it reads packets from
- the internal receive buffer
- the snaplen (`65536` in my code), the timeout and the promiscuous flag
- the **link-layer type** of the interface (Ethernet, Wi-Fi, loopback...)
- any BPF filter you set, error strings, and so on

You never read its fields directly. You just pass it to other functions:

- `pcap_loop(adhandle, ...)`
- `pcap_close(adhandle)`
- `pcap_datalink(adhandle)`
- `pcap_setfilter(adhandle, ...)`

### Why do we always start with the Ethernet frame?

libpcap calls `packet_handler` **once per packet**, and `pkt_data` points to the start of *that one* packet.

On an Ethernet interface, the first bytes are *always* the Ethernet header, because of **encapsulation**:

```text
pkt_data
   |
   v
+--------------+-------------------+----------------+--------------+
| Ethernet hdr |     IP header     | TCP/UDP header |   payload    |
|   14 bytes   | 20-60 bytes (IHL) |  TCP: 20-60    | (e.g. HTTP)  |
|              |                   |  UDP: 8        |              |
+--------------+-------------------+----------------+--------------+
```

The IP header isn't at byte 0. It sits *inside* the Ethernet frame, and TCP/UDP sits *inside* the IP packet. So you have to parse from the outside in.

#### The Ethernet frame

```text
| PREAMBLE | DEST ADDR | SRC ADDR | TYPE | DATA      | FCS |
|    8     |     6     |    6     |  2   | 46-1500   |  4  |
  ^^^^^^^^                                            ^^^^^
  removed by the network card (NIC) before libpcap sees the packet
```

So what you get in `pkt_data` starts at **Destination Address**:

```text
pkt_data[0..5]    -> destination MAC  (6 bytes)
pkt_data[6..11]   -> source MAC       (6 bytes)
pkt_data[12..13]  -> type             (2 bytes, big-endian -> use ntohs)
pkt_data[14...]   -> data (the next protocol's header starts here)
```

That's exactly `struct ether_header` from `<net/ethernet.h>`: `ether_dhost[6]`, `ether_shost[6]`, `ether_type`. It's **14 bytes**.

#### Each layer tells you what the next one is

This is the key point. You don't guess anything. **Every header has a field that says what comes next:**

| Layer | Field that names the next layer | Field that gives the offset |
|---|---|---|
| Ethernet | `ether_type` (EtherType) | Fixed: 14 bytes |
| IP | `ip_p` (protocol): `6` = TCP, `17` = UDP, `1` = ICMP | `ip_hl * 4` (IHL) |
| TCP / UDP | Destination/source port, by convention: `80` = HTTP, `53` = DNS... | TCP: `th_off * 4`; UDP: 8 bytes |

Common EtherType values:

| EtherType | Next protocol |
|---|---|
| `0x0800` | IPv4 |
| `0x86DD` | IPv6 |
| `0x0806` | ARP |
| `0x8100` | VLAN tag (adds 4 more bytes before the real type) |

TCP and UDP are **never** EtherType values. You find them in the **Protocol** field of the IP header.

So the parsing in this lab goes like this:

```c
ethptr = (struct ether_header *) pkt_data;
if (ntohs(ethptr->ether_type) != ETHERTYPE_IP) return;  // not IPv4 (0x0800)

ip_offset = sizeof(struct ether_header);                // 14
ipptr = (struct ip *) (pkt_data + ip_offset);
if (ipptr->ip_p != IPPROTO_TCP) return;                 // not TCP (6)

l4_offset = ip_offset + ipptr->ip_hl * 4;               // skip the IP header
tcpptr = (struct tcphdr *) (pkt_data + l4_offset);
const u_char *payload = pkt_data + l4_offset + tcpptr->th_off * 4;   // HTTP starts here
// always check you stay below pkt_data + header->caplen
```

My code already does this down to the TCP/UDP ports, using nested `switch` statements instead of `return`.

### Pointers and offsets inside `pkt_data`

`ethptr` and `pkt_data` hold the same address. The cast doesn't copy or cut anything: the type only tells the compiler how to read the bytes that start at that address.

```text
address:  1000  1001  ...  1005  1006  ...  1011  1012  1013  1014  ...
         +-----+-----+---+-----+-----+---+-----+-----+-----+-----+-----
bytes:   | 00  | 1a  |...| 5e  | ff  |...| aa  | 08  | 00  | 45  | ...
         +-----+-----+---+-----+-----+---+-----+-----+-----+-----+-----
         |<--- ether_dhost --->|<-ether_shost->|<-- type ->|<- IP header ...
            ^                                                 ^
            |                                                 |
pkt_data  = 1000  (const u_char *)                  ipptr   = 1014  (struct ip *)
ethptr    = 1000  (struct ether_header *)
```

`ip_offset` and `l4_offset` are plain numbers: how many bytes to skip from `pkt_data` to reach each header. L4 means layer 4 (transport): TCP or UDP.

```text
pkt_data
|
v
+------------+--------------+-------------+---------
|  Ethernet  |      IP      |  TCP / UDP  |  data
|  14 bytes  |  20 or more  |             |
+------------+--------------+-------------+---------
0            14             34 (if the IP header is 20 bytes)
             ^              ^
             |              |
             ip_offset      l4_offset = ip_offset + ip_hl * 4
```

- `ip_offset` is always 14 in this code (`sizeof(struct ether_header)`).
- `l4_offset` is calculated for each packet, because the IP header can carry options. Usually `ip_hl = 5`, so 5 * 4 = 20 bytes, and 14 + 20 = 34.

### How do I know which fields are there?

You don't have to guess this either. There are two kinds of headers.

**Fixed headers** always have the same size and layout. You just cast a struct and read it:

- **Ethernet:** always 14 bytes, always the same 3 fields.
- **UDP:** always 8 bytes: source port, destination port, length, checksum.

**Variable headers** can have optional fields, so they have a **length field** that says how big the header really is:

- **IPv4:** the first 20 bytes are always there. Then there are 0 to 40 bytes of options.

    ```text
    byte 0 = | Version (4 bits) | IHL (4 bits) |
    ```

    - `Version` = 4 for IPv4.
    - `IHL` = header length **in 32-bit words** (groups of 4 bytes), so `ip_header_len = IHL * 4`.
    - IHL = 5 means 20 bytes (no options, the most common case), and IHL = 15 means 60 bytes (maximum).

- **TCP:** same idea. The first 20 bytes are always there, plus 0 to 40 bytes of options. Byte 12 of the TCP header holds the **Data Offset** (top 4 bits), which is the header length in 32-bit words, so `tcp_header_len = th_off * 4`.

So you **never parse the options to skip them**. You just jump `IHL * 4` bytes and you're at the TCP/UDP header.

### Checking the boundaries with `caplen`

- `header->caplen` is the number of bytes libpcap actually copied into `pkt_data`. Valid bytes are `pkt_data[0]` up to `pkt_data[caplen - 1]`.
- `header->len` is the original length of the packet, which can be bigger if only a part was captured.

**Before you read any header, check that it fits**, and check again at every layer:

```c
if (header->caplen < 14) return;                  // not even a full Ethernet header
```

!!! note "Packets bigger than the MTU"
    Linux often enables Generic Receive Offloading (GRO), which joins TCP segments early, often even in the NIC hardware. So the program can receive packets bigger than the 1500 B MTU, although the packets on the wire respect it.

### Byte order

The information in the packet buffer is written in **network byte order** (big-endian), while Intel machines work the opposite way (little-endian). So all the multi-byte fields that we read as numbers (e.g., TCP/UDP ports) have to be converted with `ntohs()` or `ntohl()` before using them. See [Endianness](../../05-pcap-programming/index.md#endianness).

---

## Exercises

### Exercise: Parsing common protocol headers

**Task:** capture all the packets generated and received by the host on the `eth0` interface, parse each one, and print a single line per packet. If some information is not available (e.g., the ports when the packet is neither TCP nor UDP), leave the field blank.

**Solution:**

```c
#include <stdio.h>            /* Standard C include file for I/O functions */
#include <time.h>             /* Include file for time manipulation functions */
#include <pcap.h>             /* Include files for libpcap functions */
#include <net/ethernet.h>     /* Definition of the 'ether_header' structure */
#include <netinet/ip.h>       /* Definition of the 'ip' structure (IPv4 header) */
#include <netinet/tcp.h>      /* Definition of the 'tcphdr' structure */
#include <netinet/udp.h>      /* Definition of the 'udphdr' structure */
#include <arpa/inet.h>        /* ntohs(), inet_ntop() */

/* Prototype of the packet handler */
void packet_handler(u_char *param, const struct pcap_pkthdr *header, const u_char *pkt_data);

/*
struct pcap_pkthdr {
    struct timeval ts; // timestamp
    bpf_u_int32 caplen; // captured packet length
    bpf_u_int32 len;    // total packet length
}
struct timeval {
    long tv_sec;    // seconds
    long tv_usec;    // microseconds
}
struct ether_header {
    u_int8_t ether_dhost[6];    // 6 bytes destination address
    u_int8_t ether_shost[6];    // 6 bytes source address
    u_int16_t ether_type;   // 2 bytes ethertype
}
struct ip {                 // 20 bytes without options
    unsigned int ip_hl:4;   // header length, in 4-byte words (4 bits)
    unsigned int ip_v:4;    // version (4 bits)
    u_int8_t ip_tos;        // type of service
    u_int16_t ip_len;       // total length
    u_int16_t ip_id;        // identification
    u_int16_t ip_off;       // fragment offset field
    u_int8_t ip_ttl;        // time to live
    u_int8_t ip_p;          // protocol: 6 = TCP, 17 = UDP, 1 = ICMP
    u_int16_t ip_sum;       // checksum
    struct in_addr ip_src;  // source address (4 bytes)
    struct in_addr ip_dst;  // destination address (4 bytes)
};
struct tcphdr {             // 20 bytes without options
    u_int16_t th_sport;     // source port
    u_int16_t th_dport;     // destination port
    u_int32_t th_seq;       // sequence number
    u_int32_t th_ack;       // acknowledgement number
    u_int8_t th_x2:4;       // unused (4 bits)
    u_int8_t th_off:4;      // data offset = TCP header length, in 4-byte words (4 bits)
    u_int8_t th_flags;      // SYN, ACK, FIN, RST, PUSH, URG
    u_int16_t th_win;       // window
    u_int16_t th_sum;       // checksum
    u_int16_t th_urp;       // urgent pointer
};
struct udphdr {             // always 8 bytes
    u_int16_t uh_sport;     // source port
    u_int16_t uh_dport;     // destination port
    u_int16_t uh_ulen;      // length of UDP header + data
    u_int16_t uh_sum;       // checksum
};
*/
int main(int argc, char **argv)
{
    pcap_t *adhandle;
    char errbuf[PCAP_ERRBUF_SIZE];

    if (argc != 2)
    {	
        printf("Usage: %s network_device_name (e.g., eth0)\n\n", argv[0]);
        return -1;
    }

    /* Open the capture device */
    if ( (adhandle= pcap_open_live(argv[1],  // name of the device
                              65536,         // portion of the packet to capture
                                             // Warning: with GRO, IP packets can be even larger
                              1,             // promiscuous mode
                              1000,          // read timeout, 1 second
                              errbuf         // error buffer
                              ) ) == NULL)
    {
        fprintf(stderr,"Unable to open the adapter: either %s is not supported by libpcap, ", argv[1]);
        fprintf(stderr, "or you do not have 'superuser' privileges\n\n");
        return -1;
    }

    printf("\nlistening on %s...\n", argv[1]);

    /* start the capture */
    pcap_loop(adhandle, 0, packet_handler, NULL);

    pcap_close(adhandle);
    return 0;
}


/* 
Callback function invoked by libpcap for each incoming packet
*header is metadata of the packet
*pkt_data is the packet data
*/
void packet_handler(u_char *param, const struct pcap_pkthdr *header, const u_char *pkt_data)
{
    struct tm *tm;
    char timestr[32];
    time_t local_tv_sec;
    struct ether_header *ethptr;
    struct ip *ipptr;                   /* IPv4 header */
    struct tcphdr *tcpptr;              /* TCP header */
    struct udphdr *udpptr;              /* UDP header */
    unsigned int ip_offset;             /* where the IP header starts in the packet */
    unsigned int l4_offset;             /* where the TCP/UDP header starts in the packet */
    char ip_src[INET_ADDRSTRLEN];       /* IP addresses as text, e.g. "192.168.1.10" */
    char ip_dst[INET_ADDRSTRLEN];

    /* check that the full Ethernet header (14 bytes) was captured before reading it */
    if (header->caplen < sizeof(struct ether_header)) return;

    /* we know that the first 14 bytes will give me the addresses, and the type of the following data
    Cast the packet buffer into a pointer to an Ethernet frame 
    */
    ethptr = (struct ether_header *) pkt_data;

    /* Convert the timestamp to a readable format */
    local_tv_sec = header->ts.tv_sec;
    tm= localtime(&local_tv_sec);
    strftime(timestr, sizeof timestr, "%Y-%m-%d %H:%M:%S", tm);
    /*
    professor example
    %s. -> timestr -> "2026-12-11 15:42:07" (. -> separates seconds from microseconds)
    %.6ld -> header-> ts.tv_usec -> the microseconds always with 6 digits
    %d -> header->len (real length of the packet in bytes)
    printf("%s.%.6ld (len %d) - ", timestr, header->ts.tv_usec, header->len);
    */

    printf("%s.%.6ld %02x:%02x:%02x:%02x:%02x:%02x -> %02x:%02x:%02x:%02x:%02x:%02x  ",
        timestr,
        header->ts.tv_usec,
        ethptr->ether_shost[0], ethptr->ether_shost[1], ethptr->ether_shost[2], ethptr->ether_shost[3], ethptr->ether_shost[4], ethptr->ether_shost[5],
        ethptr->ether_dhost[0], ethptr->ether_dhost[1], ethptr->ether_dhost[2], ethptr->ether_dhost[3], ethptr->ether_dhost[4], ethptr->ether_dhost[5]);

    /* Level 1: the EtherType says what comes after the Ethernet header */
    switch (ntohs(ethptr->ether_type))
    {
        // case 0x800: printf("IP\n"); break;
        // case 0x806: printf("ARP\n"); break;
        // case 0x86dd: printf("IP6\n"); break;
        // default: printf("Unknown\n"); break;
        case ETHERTYPE_IP:      /* 0x0800 - IPv4 */
            /* the IP header starts right after the 14 bytes of the Ethernet header */
            ip_offset = sizeof(struct ether_header);

            /* never read beyond the captured bytes (README section 2.6)
            caplen -> bytes captured by libpcap and we have in pkt_data
            sizeof(struct ip) at least 20 bytes            
            */
            if (header->caplen < ip_offset + sizeof(struct ip))
            {
                printf("IP (truncated)\n");
                break;
            }
            /* ipptr is a pointer to a struct ip. pkt_data points to the first byte of the packet (offset 0),
            so pkt_data + ip_offset points to byte 14, where the IP header starts.
            The cast only changes how those bytes are read, nothing is copied */
            ipptr = (struct ip *) (pkt_data + ip_offset);

            /* inet_ntop = network to presentation: converts the 4 bytes of an IP into text
            AF_INET        -> IPv4 address
            &ipptr->ip_src -> where it reads: the 4 bytes inside the packet
            ip_src         -> where it writes: my char array, e.g. "172.20.234.128"
            sizeof ip_src  -> size of my array (16), so it never writes beyond it
            ntohl() is not needed, inet_ntop expects network byte order
            */
            inet_ntop(AF_INET, &ipptr->ip_src, ip_src, sizeof ip_src);
            inet_ntop(AF_INET, &ipptr->ip_dst, ip_dst, sizeof ip_dst);

            /* no \n here: the protocol and the ports are printed later on the same line */
            printf("%s -> %s  ", ip_src, ip_dst);

            /* the minimum valid IP header length is 5 words (20 bytes) */
            if (ipptr->ip_hl < 5)
            {
                printf("IP (invalid header length)\n");
                break;
            }

            /* the IP header length is in 4-byte words, and it can be > 20 bytes (options) */
            l4_offset = ip_offset + ipptr->ip_hl * 4;

            /* Level 2: the IP protocol field says what comes after the IP header */
            switch (ipptr->ip_p)
            {
                case IPPROTO_TCP:   /* 6 */
                    if (header->caplen < l4_offset + sizeof(struct tcphdr))
                    {
                        printf("TCP (truncated)\n");
                        break;
                    }
                    tcpptr = (struct tcphdr *) (pkt_data + l4_offset);
                    printf("TCP  %u -> %u\n", ntohs(tcpptr->th_sport), ntohs(tcpptr->th_dport));
                    break;

                case IPPROTO_UDP:   /* 17 */
                    if (header->caplen < l4_offset + sizeof(struct udphdr))
                    {
                        printf("UDP (truncated)\n");
                        break;
                    }
                    udpptr = (struct udphdr *) (pkt_data + l4_offset);
                    printf("UDP  %u -> %u\n", ntohs(udpptr->uh_sport), ntohs(udpptr->uh_dport));
                    break;

                case IPPROTO_ICMP:  /* 1 - no ports */
                    printf("ICMP\n");
                    break;

                default:            /* other protocol carried by IP - no ports */
                    printf("IP proto %u\n", ipptr->ip_p);
                    break;
            }
            break;

        /* not IPv4: no IP addresses and no ports, the fields stay blank */
        case ETHERTYPE_ARP:     /* 0x0806 */
            printf("ARP\n");
            break;
        case ETHERTYPE_IPV6:    /* 0x86DD */
            printf("IPv6\n");
            break;
        default:
            printf("Unknown (0x%04x)\n", ntohs(ethptr->ether_type));
            break;
    }

    /* with professor code, it prints (2026-12-11 16:57:33.407035 (len 90) - IP)*/
}
```

**Result:**

<figure markdown="span">
  ![libpcap output](../../images/lab-pcap.png){ width="600" }
  <figcaption>libpcap output (source: Lab in Software Networking course)</figcaption>
</figure>



---

## Answers to my questions

!!! info
    The answers marked with (*) were written by Claude.

### What is a socket?

A network socket is a software endpoint that lets two programs send and receive data across a network or on the same computer. An internet socket is defined by a combination of a transport protocol (such as TCP or UDP), an IP address, and a port number.

### What is a Win32 platform?

It is a programming interface that allows developers to create applications for Windows.

### What is WinPcap?

WinPcap is an open source library for packet capture and network analysis for the Win32 platforms. It allows us to capture raw packets and filter packets. This is different from most networking applications, which access the network through widely used operating system primitives such as sockets.

### What is the difference between polling and event-driven programming? (*)

- **Polling:** my program asks for the next packet when it wants, with `pcap_next_ex()` inside its own loop.
- **Event-driven:** I give a callback function to `pcap_loop()`, and libpcap calls it every time a packet arrives. This is the model used in this lab:

```c
int pcap_loop(pcap_t *p, int cnt, pcap_handler callback, u_char *user);
```

### What is `struct tm`? (*)

It is a structure of the C standard library (`<time.h>`) that stores a date separated into fields: year, month, day, hour, minutes and seconds. `localtime()` converts the seconds of the packet timestamp into this structure, and `strftime()` converts it into text.

---

## What I learned

- In this laboratory I understand in more appropriate way how the protocols are encapsulated in raw packets, and understand the flow of a packet when arrives to a Network Card Interface (NIC), and pass through each layer of the networking stack, L2 Ethernet frames, L3 IP packets, L4 TCP/UDP segments. It is also really nice to know the different things that we can do to improve the performance of high speed networks in the world, trying to discard or filter the packets based in your rules or policies, to not overweight the network, only taking in account the packets interested for me.
Also, trying to understand the datastructures of the networking topics that linux implements, how to search, the principal documentations about the kernel, and networking topics, and finally understand a little bit more how pointers work, and how can you use it in order to take and split the correct information of a big buffer of data.

---

## Resources

- [Pcap Programming](../../05-pcap-programming/index.md): my class notes
- [Software Networking Labs](https://github.com/netgroup-polito/software_networking_labs): official repository of the course
- [My forked repository](https://github.com/Santiago1023/software_networking_labs/tree/main/HTTP-processing): my code and experiments
- [libpcap API documentation](https://www.tcpdump.org/manpages/pcap.3pcap.html)
- [Programming with pcap](https://www.tcpdump.org/pcap.html): how to create a packet capture program
