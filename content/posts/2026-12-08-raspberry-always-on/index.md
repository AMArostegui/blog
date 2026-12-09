---
title: "How much does it cost having my Raspberry Pi 4B+ always on?"
date: 2026-12-08
draft: false
tags: [General, Hardware]
author: "Antonio Miras"
description: ""
showToc: false
---

In a [a previous post]({{< ref "/posts/2026-09-23-my-backup-system" >}}) about my backup system I wrote I have an always-on **Raspberry Pi 4B+**. I ended up setting up this machine to run background processes, not because I need its storing capacity. Storage is already covered by a **HP Server** I own, but that box is too power hungry to be always powered on. I also use my Raspberry as a *remote* for my private git repositories.

The thing is I didn't bother measuring power and costs. I kept my HP Server on a few months and noticed my power bill increased, so I decided it would be easier to just keep a Raspberry (3B+ back then) that just sips power, was dirt cheap and whose compute was enough for my needs back then.

First, out of curiosity, let's see how the AI bubble has affected Raspberry prices. I bought my 8GB 4B+ from Amazon, in June 2025 for 71€ + taxes.

![Raspberry PI Bill](images/raspi-bill.png)

it is now listed at Amazon at 185.16€ (153.02€ + taxes), which is more than double of what I paid

![Raspberry PI now, at Amazon](images/raspi-amazon-now.png)

indeed prices have gone to shit. Thank god I'm not into gaming or any other memory or GPU intensive activity. I bought my previous Raspberry 3B+ for about 39€ in 2018 although it came with just 1GB of memory, with no other variant available. In fact, that 1GB was the reason I needed to upgrade, because my background Python processes load several frameworks and 1GB was, of course, insufficient even for a headless system.

But back to my Raspberry power usage. The [official docs](https://www.raspberrypi.com/documentation/computers/raspberry-pi.html?utm_source=chatgpt.com#:~:text=The%20following%20table%20describes%20the%20current) show these figures

| Operating state | Current | Power |
| --- | --- | --- |
| Shutdown | 23 mA | 0.115 W |
| **Idle** | **600 mA** | **3.00 W** |
| Boot (average) | 700 mA | 3.50 W |
| Boot (peak) | 850 mA | 4.25 W |
| Video playback (average) | 780 mA | 3.90 W |
| Stress test (average) | 1,200 mA | 6.00 W |
| Stress test (peak) | 1,250 mA | 6.25 W |

This is what I measured, idling

![Raspberry PI idling](images/raspi-idling.png)

I'm getting much less than the 3.00 W advertised. However, the docs states official measures had been done with an HDMI monitor, keyboard and mouse connected.

The stress test went like this

![Raspberry PI stress test](images/raspi-stress-test.jpg)

5.8 W, compared to the 6.0 W advertised. I could have make it worse by running a memory stress test concurrently with the CPU burning, but I leave it like this; it's clear we can trust the official figures.

![Raspberry PI UI stress test](images/raspi-ui-stress-test.png)

How much does it cost having my Raspberry always one per month? My background processes are not very demanding, so let's assume a constant usage of **3 W** and a **0.20 kWh** cost, that is realistic after checking my recent bills.

![Expected power consumption](images/expected-usage.png)

0.44€/month is ridiculous. It's incredible how you can have workable computing power for so little energy, this kind of humble devices are also proof of how hardware has advanced recent years. In this test, it took **38:27 minutes** to consume **0.003 kWh**

![Raspberry PI total usage](images/raspi-total-usage.jpg)

I said at the beginning I hadn't really measured the energy usage of my *HP Server*, so now is a good time to do so. It uses **5.7 W** while powered off. Just by having the thing plugged, you're spending the same power than the Raspberry working at full force.

![HP Server powered off](images/hp-powered-off.jpg)

Idling uses about **33 W**, about x10 times more than the Rapsberry

![HP Server idling](images/hp-idling.jpg)

I was thinking to run a stress test, just for the laughs, but the point is already proven, so I gave up. The HP Server took just **4:30** minutes to use the same **0.003** kWh the Raspberry used in 38:27 minutes.



