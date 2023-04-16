## Core principles:

### Service network isolation

Service containers should not access Internet via retro network. They should have their own clean Internet access. This is to help debugging and of course security since in the retro network there can be literally anything.

### Internet Protocol separation on L2

If there are Ethernet tunnels between sites, DHCP packets must be blocked. Ethernet L2 access allows playing IPX games but shouldn't cause IP routing issues.

### No unnecessary cloud dependencies

Services should not depend too much on Internet connectivity, if possible. When something can be processed or stored locally, do it.

For example, HTTP retro proxy should process the content locally but for Internet Archive, of course, online access is fine.
