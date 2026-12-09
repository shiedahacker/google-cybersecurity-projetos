[Português](README.md) · **English**

# Comparison between Wireshark and tcpdump

> **Context:** Google Cybersecurity Professional Certificate (Sound the Alarm: Detection and Response course)
> **Skills:** network traffic analysis, packet capture, capture and display filters, research in official documentation

## Project description

In this activity, I researched the differences and similarities between Wireshark and tcpdump, two tools that analysts use to capture and analyze network packets. I mainly used the official sources: the Wireshark user guide, the tcpdump website and the tcpdump manual page (man page).

Then, I organized what I learned in a Venn diagram. Each circle shows what is unique to each tool, and the middle shows what they have in common.

The completed diagram is in [`wireshark-tcpdump-comparison-en.pdf`](wireshark-tcpdump-comparison-en.pdf).

![Venn diagram comparing Wireshark and tcpdump](wireshark-tcpdump-diagram-en.png)

## Analysis

| Criteria | Wireshark | tcpdump |
|---|---|---|
| Interface | Graphical (GUI), with packet list, details and bytes panes | Command line, with no graphical interface |
| License | Open source, GPL v2 | Open source, BSD |
| Where it runs | Windows (with Npcap), macOS and Linux | More common on Linux and Unix, uses libpcap |
| Analysis | Decodes and colorizes hundreds of protocols and creates statistics | Shows a text summary of each packet |
| Filters | Capture filters and display filters | Capture filters (libpcap syntax) |
| Recommended use | Detailed investigation of a capture | Quick captures, including on remote servers over SSH |
| Limitation | Uses a lot of memory on large captures | Text output is harder to read in long analyses |

**Similarities:**
- Both are free and open source.
- Both capture live traffic and save it to pcap files.
- Both use the libpcap capture filter syntax (BPF).
- Both need special permissions to capture traffic from the network interface.

## What I learned

- The two tools complement each other. I can capture with tcpdump on a server (`-w` saves the file) and then open the pcap file in Wireshark to analyze it calmly.
- Wireshark is better to understand the details of a protocol. tcpdump is better when I need something quick or do not have a graphical interface.
- Reading the official documentation is the safest way to confirm how a tool works.
