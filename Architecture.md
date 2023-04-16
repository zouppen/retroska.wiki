This project is about providing services for real hardware from the 1990s. The time range is not exact and may extend in the future but the point is to provide containers serving real computers, not emulators. Letting emulators to interact with real hardware is in our scope, too.

## Network

We are focused on Ethernet connectivity but open in supporting other means of data transfer, too.

### Service network isolation

Service containers should not access Internet via retro network. They should have their own clean Internet access. This is to help debugging and of course security since in the retro network there can be literally anything.

### Internet Protocol separation on L2

If there are Ethernet tunnels between sites, DHCP packets and using your own gateway from another site must be blocked. Ethernet L2 access allows playing IPX games but shouldn't cause IP routing issues.

Allowing IP broadcast packets between sites should be allowed to all or most services, for example Samba share browsing is a very useful feature.

### Protect yourself and the Internet

Old computers often run old software which has many exploits known for decades. 

For example, router firewall should stop SMTP and SMB to the outside world, in case your ISP doesn't do it. Inside the network or between tunnels, having fun with the old protocols should be allowed if not even promoted.

## Containers

We do no ideological containerization but think it as real computers in a server room back then.

### Do not fragment too much

Grouping services is totally fine for things which people want to come in one package even though it consists of different services. 
Some examples:

* File server can serve both FTP and SMB.
* Internet router can have DHCP, name server and time server

### No unnecessary cross-dependencies

If possible, service containers shouldn't depend from each other. You can have a file server in the retro network without a router if you don't want any Internet.

In case if there is a case where cross-dependency can't be avoided, document it and make it intuitive for the user.

### No unnecessary cloud dependencies

Services should not depend too much on Internet connectivity, if possible. When it's practical to process or store something locally, do it.

For example, HTTP retro proxy should process the content locally but for Internet Archive, of course, online access is fine.

### Systemd is fine

Use systemd inside containers if it helps you. It helps you to restart services if they crash and allows to do socket activation, among other things.

However, if someone has already made a container which can be just added to our distribution, there's no need to force the internal container design. It's more important that we don't need to maintain something by ourselves.

### Prefer maintained software

If possible, we use maintained software only. That means we're not using Samba version 2.0 from 1999 but a recent version shipped with Debian stable, which still has has LANMAN1 support.

The point of containers is providing services for old software and hardware, not to be historical products themselves.

However, if you'd like to provide a historical server in your network as a container (with QEMU or so), it's not a problem. Just tag it accordingly as *historical* and be extra careful if interacting with the public Internet.

## History vs. fantasy

When dealing with historical computing we need to think about if we want to give an authentic historical experience or do we want to push the limits by providing services and tools which didn't exist back then.

### Let users to set their own limits

Storage was expensive back then. Nowadays it's possible to provide one terabyte disk available as a network drive from your home. It's fine. If users want to limit it by themselves, let them share smaller disks. Don't limit them.

### Tag fantasy services

When possible, tag your container or feature as *fantasy* if it is not based on tech available back then.

For example, hypertext browsers were commonplace in the late 1990s but dynamic web content was still in its infancy. So a proxy which makes modern web pages accessible and readable using Netscape 3, that's a fantasy service. It's very welcome, but should be tagged as one.

However, in case of HTTPS to HTTP proxy, a protocol translator for allowing user to communicate with modern computers but not mangling the payload, then I wouldn't consider it fantasy, just a compatibility tool. Especially since there are lots of old websites still online, but those are served nowadays with HTTPS only, making the once accessible content beyond reach of old software.

### You've got a supercomputer

When thinking about what was possible back then, consider your laptop or Raspberry Pi hosting Retroska as a server room hosting mainframes of that era. So if it's just much storage or computing power you are providing to your network, that's not fantasy. You just got too little money back then.

## Community guidelines

### Have fun while computing

This is not a research project. It's about providing tools and services for retro computing and we don't aim for comprehensive support for all the protocols out there in the 1990s. If it's interesting or fun to you, then do it!

While we can decide what tools we support on our project we are not throwing gasoline to the embers of old browser, editor, etc. wars out there. For example, we may include a service which only works on a specific version of Netscape but if someone sends a patch for making it work on IE as well, we will most likely accept that as well.

Remember, probably the most of the people shouting *AMIGAAA!* nowadays at demo parties were PC lamers back then. Or not even born yet. :-) Respect each other!

### Build your own community rules

In this document we described how the software is designed and how things are organized inside the developer and packaging community. However, you are free to use the software for any purpose while remembering no warranty is provided. Set up your own rules in your private network. When connecting LAN networks together with someone, it's a good practice to negotiate the network rules.
