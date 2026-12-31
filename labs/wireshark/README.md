# Wireshark | From DNS to a TCP connection

**Practice guide** · Use your own lab traffic.

1. Start a capture on the active VM interface. Run `curl --http1.1 -I https://example.com` and stop the capture.
2. Filter with `dns.qry.name == "example.com"`. Record the returned addresses. A cached answer or encrypted DNS can leave no visible DNS exchange.
3. Filter with `tcp.dstport == 443 && tcp.flags.syn == 1 && tcp.flags.ack == 0`. Compare the destination with the DNS answers.
4. Select the matching packet and isolate its TCP stream using `tcp.stream == 0`, replacing 0 with the observed stream index.

| Packet | Direction | Frame number |
| --- | --- | --- |
| SYN | Client → server | … |
| SYN, ACK | Server → client | … |
| ACK | Client → server | … |

**Interpretation** — A completed handshake confirms TCP connectivity. To assess the HTTPS request, also check TLS negotiation and the HTTP status printed by curl.

[Back to profile](../../README.md)