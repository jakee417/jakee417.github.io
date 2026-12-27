---
layout: page
title: Networks — Support & Privacy
permalink: /networks/
---

Networks (listed on the App Store as Networks 200) is a network-diagnostics toolkit for iPhone and iPad: LAN search with device name, manufacturer, IP and MAC address (iOS 27), plus Ping, Ports with dedicated tools for HTTP, SSH, DNS, MQTT, SNMP, SMB, UPnP and Wake-on-LAN, Traceroute, DNS lookups, Identity, and iPerf3 throughput testing for the hosts you save.

## Support

Questions or bug reports: [jake.e.taylor1@gmail.com](mailto:jake.e.taylor1@gmail.com)

When reporting a problem, it helps to include your iOS version, whether the target device was on the same Wi-Fi network, and what the tool showed. Note that MAC addresses and manufacturers in LAN search require iOS 27; on iOS 26 the scan shows names, IPs, ports and services instead. If devices don't appear, check that Networks has Local Network permission (Settings → Privacy & Security → Local Network) and that you're on Wi-Fi, not cellular.

## Privacy Policy

Networks collects no data. There is no account, no analytics, no advertising, and no tracking. Nothing you do in the app is transmitted to the developer.

Your watchlist and tool settings are stored on your device and sync through your own iCloud account, so they follow you across your devices. The developer has no access to them. An MQTT password you enter is stored in your iCloud Keychain. Location permission, if you grant it, is used only to read the name of the Wi-Fi network you're connected to, on your device.

The app talks to your local network because that is its job: LAN search pings devices on your Wi-Fi subnet, browses Bonjour services, and — on iOS 27, using Apple's Network Topology Observation entitlement — reads the ARP table to show MAC addresses and manufacturers. Ping, Traceroute, iPerf, Ports, HTTP and the other tools connect only to hosts you enter or discover on your own network. Everything the app learns about your network is displayed on your device only.

Two lookups can leave your device, both only when you ask for them. The DNS tool queries the DNS server your network configured (the same one your device already uses); that server receives the query itself, as any DNS lookup requires. The Update IANA listings button in Settings downloads the official IANA service-name registry from IANA, only when you tap it. The developer receives and stores none of this.

_Last updated: 2026-12-27_
