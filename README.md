Dynamic Host Configuration Protocol (DHCP)
DHCP eliminates the need to manually configure IP settings for every device on a network. 
When a device joins a network, DHCP automatically distributes crucial details:
IP Address: The unique identifier for your device.
Subnet Mask: Defines the size of the local network.
Default Gateway: The router's IP address that allows traffic to leave the local network.
DNS Server Addresses: Tells your device where to send domain name lookup requests.
DHCP assigns these settings temporarily using a "lease" time. 
The device-to-server communication relies on the DORA process: Discover, Offer, Request, and Acknowledge.

Domain Name System (DNS)
Computers communicate using IP addresses, but humans use domain names.
DNS bridges this gap.When you type a URL into your browser, your device queries a DNS server to ask for the corresponding numerical IP address. 
This process involves a hierarchical system of servers:Recursive Resolver: Often your ISP or a public provider (like Cloudflare at 1.1.1.1 or Google at 8.8.8.8).
Root Servers: Direct the query to the correct Top-Level Domain (TLD) server.
TLD Servers: Point to the server holding the specific website records (e.g., .com or .org).
Authoritative Name Servers: Provide the final IP address of the requested server so your device can load the site
