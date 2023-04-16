While we like a lot about the ability to browse file shares on different machines cross-site and playing IPX games, debugging network problems in site-to-site L2 environment is often very time-consuming.

We use the concept of sub-subnet in site-to-site tunnelling. The whole network is a 10.110.0.0/16 subnet and each site chooses a /8 sub-subnet from the range 10.110.0.0/8 - 10.110.255.0/8.

Mild filtering on site-to-site L2 tunnels is done to avoid the most common issues:

* Incoming DHCP packets are dropped and logged. Prevents rogue DHCP.
* Incoming ARP who-has packets of our own sub-subnet are dropped and logged. Minimizes the exposure of IP misconfiguration.
* Incoming IP packets with target IP outside of our own sub-subnet are dropped and logged. Disallows the use of someone else's Internet gateway.
* Outgoing DHCP packets are dropped to reduce network traffic.
* Outgoing ARP who-has packets of our own sub-subnet are dropped. Reduces network traffic.
* IPv6 is dropped, both directions. Introduced in 1995, but saw only little use during 1990s. Maybe add config option for this.

NB! Joining any site-to-site network is totally voluntary and you can do it with your friends to connect to the same local area network. If you do, you should also agree on your network rules, e.g. what is considered fair behaviour.