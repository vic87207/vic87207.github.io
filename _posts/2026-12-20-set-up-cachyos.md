---
title: Got CachyOS!
date: 2026-12-20 22:40 -0500
categories: [BLOG_POST, CACHYOS]
tag: [random,blog,cachyos]
---

# I revived the ryzan!!

So I been having nvme problem with the **Ryzan** desktop for awhile now. The desktop is still not reading the nvme, but at least I got cachyos on one of the ssd so at least this is usable now!

Right now the problem I think is the .m2 connection, because the nvme seems to be reading in an usb enclosure just not the m2.

It's also causing cachy to boot up very slow when plugged in so I probably should pull it out at some point.

I also took some time to get the connection between the cachy desktop and pihole @ raspberrypi working. That was annoying. Caddy and pihole were both configured so that we can only find the dns through wifi and not wired so it was a pain to fix.

Anyways, ideally I want to be able to stream games from the cachy, fix the nvme hopefully, and set up a backup service for the nextcloud/immich/everythinginthepihole I think.

Very exciting stuff!!
