## Network

### Service network isolation

Service containers should not access Internet via retro network. They should have their own clean Internet access. This is to help debugging and of course security since in the retro network there can be literally anything.

### Internet Protocol separation on L2

If there are Ethernet tunnels between sites, DHCP packets must be blocked. Ethernet L2 access allows playing IPX games but shouldn't cause IP routing issues.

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

Services should not depend too much on Internet connectivity, if possible. When something can be processed or stored locally, do it.

For example, HTTP retro proxy should process the content locally but for Internet Archive, of course, online access is fine.

### Systemd is fine

Use systemd inside containers if it helps you. It helps you to restart services if they crash and allows to do socket activation, among other things.

However, if someone has already made a container which can be just added to our distribution, there's no need to force the internal container design. It's more important that we don't need to maintain something by ourselves.