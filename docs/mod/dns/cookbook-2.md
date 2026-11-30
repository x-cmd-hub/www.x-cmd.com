---
url: /mod/dns/cookbook-2.md
---

# Slow pages? Set this "rejected IP" as your DNS and watch the first paint fly

You click a link, the browser spins for three seconds, a blank screen for two more, and the content trickles in. My first thought was the Wi-Fi was acting up, so I restarted the router. My second thought was that my broadband plan wasn't enough, and I almost upgraded. Then I ran a quick command in the terminal and realized the problem wasn't any of those things—my computer's DNS, from the day I bought it, had always been whatever default server my ISP shoved at me.

**The default DNS your ISP gives you isn't designed to be fast. It's designed to "resolve, period."**

## The IP the whole world shunned became a network accelerator

While digging into this, I noticed something pretty interesting.

1.1.1.1—four ones, the most memorable address on the internet. But precisely because it's so memorable, countless device makers and tutorial authors used it as a placeholder in their documentation. For decades, all kinds of stray traffic from around the world has been slamming into this IP. On April Fools' Day 2018, Cloudflare announced it would turn this "hot potato" into a public DNS, with a promise to never log IPs and never sell data.

**What really struck me about this story wasn't how clever Cloudflare was being—it was the realization that the DNS I'd been using for years might be far slower than 1.1.1.1.**

## The time stolen from you by your ISP's DNS

When I dug into how DNS actually works, I found the problem was worse than I'd thought.

A DNS query is the first step of every web request. Before loading anything, the browser has to translate the domain name into an IP address—if that step takes an extra 200 milliseconds, your fast broadband and expensive router don't matter at all. And the latency of your ISP's default DNS is often 5 to 10 times higher than public DNS options.

But it's not just slow. There are even nastier problems:

* **Hijacked to ad pages**: Your ISP's DNS sometimes "helpfully" redirects non-existent domains to its own search page. Whenever I used to see those popup ads, my first thought was "this site is so full of ads"—it never crossed my mind that the problem was DNS.
* **Changing DNS and getting nothing**: I once followed an online tutorial to change my DNS, but when I opened a webpage afterward, nothing changed. I figured it was useless and quietly changed it back. Later I learned it wasn't useless—my local DNS cache was still serving up the old results. I'd missed a step.

## From "digging through system settings" to "one command"

How off-putting is manually changing your DNS? On macOS, the path is: System Settings → Network → Wi-Fi → Details → DNS → click the plus → type the IP → click OK → click Apply. Seven steps. Windows is even worse. And you're not done after that—you still have to search for "how to flush DNS cache."

So I built `x dns`, which compresses all of this into four commands:

* **See what you have**: `x dns current` — find out which DNS server you're using at a glance.
* **Compare your options**: `x dns ls` — lists Alibaba, Cloudflare, Google, DNSPod and others, each tagged with measured local latency.
* **One-click switch**: `x dns set` — pick the lowest-latency option and hit Enter. Works on macOS, Linux, and Windows with the same command.
* **Take effect immediately**: `x dns refresh` — flushes your local DNS cache. This was why my earlier DNS change seemed to do nothing—I'd only changed the setting without clearing the cache.

---

The first mile of your network speed shouldn't be held back by an ISP DNS server you've never even heard of. DNS switching is one of those "I know I should do it but keep putting it off" tasks—let four commands put an end to that. Open your terminal, run `x dns current`—I bet once you see the result, you'll want to switch.
