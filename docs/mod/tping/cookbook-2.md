---
url: /mod/tping/cookbook-2.md
---
# Cloud server won't ping? Blame the 2016 "camera rebellion"

You spin up a cloud server, SSH works, Nginx is happily serving traffic, and out of habit you fire off a ping—nothing. First instinct: the box is broken? You file a ticket, dig into the security group, poke at the firewall, and after running around the whole stack you finally realize: **cloud providers block ICMP by default. Your ping was never going to get through.**

In nearly every cloud provider's default security policy, inbound ICMP is switched off. And the reason traces back to a single internet-wide disaster kicked off by webcams.

## The day cameras took down the internet

In October 2016, Dyn—a major U.S. DNS provider—was hit by a record-breaking DDoS attack that knocked Twitter, GitHub, Reddit, Netflix and a long list of others offline. The attack source wasn't a botnet of servers. It was tens of millions of internet-connected cameras scattered around the globe, infected by a piece of malware called Mirai, that collectively "mutinied" and hurled a tidal wave of ICMP and UDP traffic at Dyn, drowning the DNS service completely.

In the aftermath, AWS, Alibaba Cloud, and Tencent Cloud all made the same call: **bake "block inbound ICMP" into the default security policy.**

## ICMP reachability ≠ service reachability

`ping` rides on ICMP. When the cloud provider blocks inbound ICMP, every ping is dropped—not because your server is down, but because the probe protocol itself was intercepted.

But even if ICMP weren't blocked, `ping` isn't a reliable way to probe a service server in the first place. ICMP has the lowest priority in the network stack—routers drop it first when they're congested. In other words, a ping failure doesn't mean your service is down, and a successful ping only proves the network layer is reachable. It says nothing about the service layer.

There's only one reliable criterion: **can a TCP connection actually be established?** Try a handshake against 22 (SSH), 80 (HTTP), 443 (HTTPS), 3306 (MySQL). Only when those handshakes complete cleanly can you be sure the port is listening and the service is responding.

That's exactly what `x tping` does. It uses TCP to handshake the target port and measures the handshake latency of the actual service port—no nmap install, no Wireshark needed.

## Read the server's real state over TCP

* **Liveness check for a new server**: You just bought a cloud instance, SSH works, but ping doesn't—it's unsettling. Run `x tping --bar my-server.com:22` and the bar chart shows SSH-port handshake latency in real time. Watch the green bars pulse and you know: *the machine is alive, ICMP just got blocked.*
* **Multi-node latency comparison**: Your service runs in Tokyo and Frankfurt. Which one's closer? Run `x tping --bar node-tokyo.com:443` versus `x tping --bar node-frankfurt.com:443`, line the bar charts up, and the faster node jumps out instantly.
* **Long-term stability observation**: You suspect a port times out intermittently and want to capture the latency distribution over a window. Run `x tping --heatmap my-server.com:443`—the heatmap lays the latency fluctuation bare, showing exactly which seconds jittered and for how long.

---

Cloud providers blocking ICMP is a done deal, but that doesn't strip you of network-probing capability. Next time ping fails, don't jump straight to "the server is dead"—try `x tping <host>:<port>` and feel the real service port over TCP.
