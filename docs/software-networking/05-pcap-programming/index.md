# Pcap Programming

---

## Libpcap

- Libpcap is an open source C library that allows to capture/send raw packets from a NIC.
- Libpcap gives you access to all the packets that are being received/sent by your NIC

Does: 

- capture raw packets
- filter traffic
- saves (filtered) traffic on file

Does not:

- parse packets
- visualize packet content

## tcpdump

- basic sniffer based on libpcap
- command line interface

tcpdump basics:

```c
-D: prints the list of network interfaces available
-i [interface]: captures from the selected interface
-s [snaplen]: captures only the first [snaplen] bytes of each packet
-n: do not resolve addresses into names (speeds up the capture and avoids generating
DNS packets within the capture)
-r [filename]: reads packets from [filename] instead of NIC
-w [filename]: saves the read packet to [filename]
```

## Libpcap programming basics

Basic workflow

<figure markdown="span">
  ![libpcap workflow](../images/libpcap-workflow.png){ width="500" }
  <figcaption>(source: Software Networking course)</figcaption>
</figure>

Data structures

<figure markdown="span">
  ![libpcap data structures](../images/libpcap-data-structures.png){ width="500" }
  <figcaption>(source: Software Networking course)</figcaption>
</figure>

Buffer boundaries

<figure markdown="span">
  ![buffer boundaries](../images/libpcap-buffer-boundaries.png){ width="500" }
  <figcaption>(source: Software Networking course)</figcaption>
</figure>

If the user reads data beyond the boundaries of a given packet but its code stays within the buffer boundaries, no errors are returned.
So, be careful to limit your processing to the current packet.

---

## Parsing packets: defining protocol headers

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


## Parsing packets: accessing to protocol fields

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
    /* Cast the raw packet to the ether_headerstructure, in order to facilitate the parsing */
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

---

There is an important term that is fundamental to code works well, sometimes you need convert data from network to host, or host to network, and understand how the Host/Network undertand or gives a format to the data (Little-endian/Big-endian)

<figure markdown="span">
  ![Endianess](../images/endianess.png){ width="500" }
  <figcaption>(source: Software Networking course)</figcaption>
</figure>

---

Other example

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
    /*This definition makes easy to get acces to each single digit, but is not efficient when we need compare addresses, in that case, better to use u_int32_t*/
    u_int8_t   ip_src[4];  /* source and dest address */
    u_int8_t   ip_dst[4];  /* source and dest address */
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

---

## Parsing packets: check for valid offset

Correct code always check for the existence of the given offset in the packet dump before accessing to the data.
(before reading data, we must always be sure that data exist)

```c 
void dispatcher_handler(u_char *temp1, const struct pcap_pkthdr *header, const u_char *pkt_data)
{
    /* ... */
    // Check if the destination IP port is 80 and the TCP is followed by a valid payload
    if ( (tcp.dport == htons(80)) && (header->caplen > (etherlen + iplen + tcplen)) ) {
        /* If so, print the (supposed) HTTP header */
        /* Please remember that the packet may not end with a \0 terminated string, hence this
        function can raise a buffer overflow */
        printf(“HTTP header: %s”, &pkt_data[etherlen + iplen + tcplen]);
    }
}
```

---

## Conclusions

- Efficiency matters, when you have a few clock cycles per packet
- Avoid copying memory
- Avoid memory allocations
- Avoid pointers
- Avoid function calls
- Consider CPU-level issues (cache alignment, cache and memory latencies, CPU cores, etc)
- Complex protocol encapsulations
