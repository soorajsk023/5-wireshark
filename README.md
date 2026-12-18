# Wireshark ICMP Ping Capture

## Capture Summary
Each capture contains **4 ICMP Echo Requests** and **4 ICMP Echo Replies** (`8` ICMP packets total per target):

* **Localhost (`localhost.pcapng`):** `127.0.0.1`
* **Default Gateway (`gateway.pcapng`):** `10.0.2.1` *(VirtualBox NAT gateway; host VM IP: `10.0.2.15`)*
* **Google (`google.pcapng`):** `142.251.126.113`

## Response Time Observations
* **Fastest responses:** **Localhost (`127.0.0.1`)** — round-trip times were sub-millisecond (`~0.03–0.06 ms`), as packets are handled entirely within the local OS loopback interface without leaving the machine.
* **Gateway (`10.0.2.1`):** Very fast (`~0.5–1.5 ms`), requiring only a single local hop to the virtual NAT gateway.
* **Slowest responses:** **Google (`142.251.126.113`)** — round-trip times were noticeably higher (`~15–25 ms`) because packets had to be routed out through the gateway across multiple external internet hops.
* **Packet loss / failures:** **None** (`0%` packet loss across all three targets; all 4 requests per target received replies).
