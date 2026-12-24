---
title: Learning Packets and Wireshark!
date: 2026-12-23 23:20 -0500
categories: [BLOG_POST, CACHYOS]
tag: [random,blog,cachyos]
---

Today we are reading Practical Packet Analysis by Chris Sanders.

In my last post I mentioned I wanted to download and learn wireshark. I browsed around the libby app and this book looks pretty good.

So far I learned learned how a packet works... kind of. I sort of learned this in school but I gotta admit I wasn't paying that much attention. The first couple chapter of this book I'm trying really hard to pay attention but I find my attention drifting away.

From what I can gather with whatever attention span I had: packet moves around in the network (and internet), here are 7 layers that get these packets moving, ip or mac address tells the packet where to go, we can capture these packets by packet sniffing, and that is what wireshark does.

Very cool.

I managed to download wireshark on cachyOS, and was able to mess around in the settings. I learned how to start the packet capturing and stop it. There are different preferences or profiles that I can set up to capture what I want or present the packets the way I want it with things like color coding.

I learned some buttonology of wireshark: I know to go to statistics to pull up what endpoints talked the most to each other, and what protocals are being used the most. I like how I can go to view and add name resolutions so I can see the name of the source of the traffic. I read the part about the drawbacks of the name resolutions but right now I like it.

I suppose in the future I need a way to... know what each of my machine's ip addresses. 

Just as I go pet my dog, came back and read about creating an host file. That may help.

From there I was distracted and went to nmap and did -sn to find all the ip addresses of my devices. I am aware the ip address may change because of... lease? I also know there's a way to make some device address more static. So I will be doing that in the future.








