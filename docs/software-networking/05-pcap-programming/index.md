# Pcap Programming

Libpcap is the library behind tools such as tcpdump. These notes cover what it does, how to write a program that captures packets with it, and how to parse those packets correctly in C.

---

## Libpcap

- Libpcap is an open source C library that allows us to capture/send raw packets from a NIC.
- It gives access to all the packets that are being received/sent by the NIC.

| Libpcap does | Libpcap does not |
|---|---|
| Capture raw packets | Parse packets |
| Filter traffic | Visualize packet content |
| Save (filtered) traffic to a file | |

### tcpdump

tcpdump is a basic sniffer based on libpcap, with a command line interface. Basic options:

| Option | What it does |
|---|---|
| `-D` | Prints the list of network interfaces available |
| `-i [interface]` | Captures from the selected interface |
| `-s [snaplen]` | Captures only the first `[snaplen]` bytes of each packet |
| `-n` | Does not resolve addresses into names (speeds up the capture and avoids generating DNS packets within the capture) |
| `-r [filename]` | Reads packets from `[filename]` instead of the NIC |
| `-w [filename]` | Saves the read packets to `[filename]` |

---

## Libpcap programming basics

### Basic workflow

<figure markdown="span">
  ![Libpcap workflow](../images/libpcap-workflow.png){ width="500" }
  <figcaption>Basic workflow of a libpcap program (source: Software Networking course)</figcaption>
</figure>

### Data structures

<figure markdown="span">
  ![Libpcap data structures](../images/libpcap-data-structures.png){ width="500" }
  <figcaption>Libpcap data structures (source: Software Networking course)</figcaption>
</figure>

### Buffer boundaries

<figure markdown="span">
  ![Buffer boundaries](../images/libpcap-buffer-boundaries.png){ width="500" }
  <figcaption>Buffer boundaries (source: Software Networking course)</figcaption>
</figure>

!!! warning
    If the user reads data beyond the boundaries of a given packet, but the code stays within the buffer boundaries, no errors are returned. So, be careful to limit your processing to the current packet.

---

## Parsing packets

### Defining protocol headers

This example prints the MAC addresses of each packet:

```c
// Define a structure that helps parsing the Ethernet header; this is possible only because the Ethernet header has fixed length
struct ether_header {
    u_int8_t ether_dhost[6];   /* 6 bytes destination address */
    u_int8_t ether_shost[6];   /* 6 bytes source address */
    u_int16_t ether_type;      /* 2 bytes ethertype */
};

int main(int argc, char **argv) { ... }

void dispatcher_handler(u_char *temp1, const struct pcap_pkthdr *header, const u_char *pkt_data)
{
    /* Pointer to the ether_header structure */
    struct ether_header *eptr;
    /* Cast the raw packet to the ether_header structure, in order to facilitate the parsing */
    eptr = (struct ether_header *) pkt_data;
    /* Print on screen the MAC addresses of each packet */
    printf("%02x:%02x:%02x:%02x:%02x:%02x --> %02x:%02x:%02x:%02x:%02x:%02x\n\n",
    eptr->ether_shost[0], eptr->ether_shost[1], eptr->ether_shost[2],
    eptr->ether_shost[3], eptr->ether_shost[4], eptr->ether_shost[5],
    eptr->ether_dhost[0], eptr->ether_dhost[1], eptr->ether_dhost[2],
    eptr->ether_dhost[3], eptr->ether_dhost[4], eptr->ether_dhost[5]);
}
```

### Endianness

Endianness is a fundamental concept for the code to work well. Sometimes you need to convert data from network to host, or from host to network, and understand how each one gives a format to the data (little-endian/big-endian).

<figure markdown="span">
  ![Endianness](../images/endianess.png){ width="500" }
  <figcaption>Endianness (source: Software Networking course)</figcaption>
</figure>

### Accessing protocol fields

#### Example 1: ethertype

This example also prints the ethertype, so it has to convert it with `ntohs()`:

```c
#ifdef WIN32
#include <winsock2.h> /* Needed for ntohs() in Windows */
#endif

struct ether_header {
    u_int8_t ether_dhost[6];   /* 6 bytes destination address */
    u_int8_t ether_shost[6];   /* 6 bytes source address */
    u_int16_t ether_type;      /* 2 bytes ethertype */
};

int main(int argc, char **argv) { ... }

void dispatcher_handler(u_char *temp1, const struct pcap_pkthdr *header, const u_char *pkt_data)
{
    struct ether_header *eptr; /* Pointer to the ether_header structure */
    u_int16_t ethertype;       /* Variable that keeps the ethertype in host-based format */
    /* Cast the raw packet to the ether_header structure, in order to facilitate the parsing */
    eptr = (struct ether_header *) pkt_data;
    /* Print on screen the MAC addresses of each packet */
    printf("%02x:%02x:%02x:%02x:%02x:%02x --> %02x:%02x:%02x:%02x:%02x:%02x",
    eptr->ether_shost[0], eptr->ether_shost[1], eptr->ether_shost[2],
    eptr->ether_shost[3], eptr->ether_shost[4], eptr->ether_shost[5],
    eptr->ether_dhost[0], eptr->ether_dhost[1], eptr->ether_dhost[2],
    eptr->ether_dhost[3], eptr->ether_dhost[4], eptr->ether_dhost[5]);
    ethertype= ntohs(eptr->ether_type); /* Converting ethertype from network byte order to host byte order */
    printf("(ethertype: 0x%04x)\n\n", ethertype);
}
```

#### Example 2: IP addresses

This example checks if the packet is an IP packet, and prints its IP addresses and length:

```c
#ifdef WIN32
#include <winsock2.h> /* Needed for ntohs() in Windows */
#endif

struct ether_header {
    u_int8_t ether_dhost[6];   /* 6 bytes destination address*/
    u_int8_t ether_shost[6];   /* 6 bytes source address */
    u_int16_t ether_type;      /* 2 bytes ethertype */
};

struct ip_header {
    u_int8_t   lenver;     /* header length + version (1 byte) */
    u_int8_t   ip_tos;     /* type of service */
    u_int16_t  ip_len;     /* total length (2 bytes) */
    u_int16_t  ip_id;      /* identification */
    u_int16_t  ip_off;     /* fragment offset field */
    u_int8_t   ip_ttl;     /* time to live */
    u_int8_t   ip_p;       /* protocol */
    u_int16_t  ip_sum;     /* checksum */
    /*This definition makes it easy to access each single number, but is not efficient when we need to compare addresses; in that case, it is better to use u_int32_t*/
    u_int8_t   ip_src[4];  /* source address */
    u_int8_t   ip_dst[4];  /* destination address */
};

int main(int argc, char **argv) { ... }

void dispatcher_handler(u_char *temp1, const struct pcap_pkthdr *header, const u_char *pkt_data)
{
    struct ether_header *eptr;
    u_int16_t ethertype;
    eptr = (struct ether_header *) pkt_data;
    ethertype= ntohs(eptr->ether_type);
    if (ethertype == 0x800)
    {
        struct ip_header *ipptr;
        ipptr = (struct ip_header *) &pkt_data[14];

        /* Print on screen the IP addresses of each packet */
        printf("%d.%d.%d.%d--> %d.%d.%d.%d (length %d)\n\n",
        ipptr->ip_src[0], ipptr->ip_src[1], ipptr->ip_src[2], ipptr->ip_src[3],
        ipptr->ip_dst[0], ipptr->ip_dst[1], ipptr->ip_dst[2], ipptr->ip_dst[3],
        ntohs(ipptr->ip_len));
    }
    else
        printf("Not an IP packet (ethertype: 0x%04x)\n\n", ethertype);
}
```

### Checking for a valid offset

Correct code always checks that the given offset exists in the packet dump before accessing the data. In other words, before reading data, we must always be sure that the data exists.

```c
void dispatcher_handler(u_char *temp1, const struct pcap_pkthdr *header, const u_char *pkt_data)
{
    /* ... */
    // Check if the destination IP port is 80 and the TCP is followed by a valid payload
    if ( (tcp.dport == htons(80)) && (header->caplen > (etherlen + iplen + tcplen)) ) {
        /* If so, print the (supposed) HTTP header */
        /* Please remember that the packet may not end with a \0 terminated string, hence this
        function can raise a buffer overflow */
        printf("HTTP header: %s", &pkt_data[etherlen + iplen + tcplen]);
    }
}
```

---

## Key takeaways

- Efficiency matters when you have only a few clock cycles per packet:
    - Avoid copying memory.
    - Avoid memory allocations.
    - Avoid pointers.
    - Avoid function calls.
- Consider CPU-level issues (cache alignment, cache and memory latencies, CPU cores, etc.).
- Consider complex protocol encapsulations.

---

## Resources

- [Software Packet Filtering](../04-software-packet-filtering/index.md): the architecture behind libpcap and BPF
- [Lab 1 - Pcap](../labs/01-pcap/index.md)
