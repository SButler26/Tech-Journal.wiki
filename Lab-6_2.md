# Summary
Make a network using multiple routers to learn subnetting

# Notes
* Serial connections between routers act as their own subnetwork
* For RIP, add the network ID of the overall network, not the network of the specific router
* Since the first and last IPs in a subnetwork can't be used for hosts, the router takes the first host ID and end devices have to start at the third
* Make sure IP addresses are all correct if something doesn't work