# Commands
* ping: tests connection to another computer
* ipconfig: shows ip address and other network information with /all added to it
* tracert: shows the route the connection takes
* nslookup: shows the ip addresses assigned to a specific system
* arp -d to drop the ARP table
* arp -a to display the ARP table

# Protocols
## OSI (Open Systems Interconnection)
### Physical
* Encoding of information
* Deals with hardware directly
### Data Link
* MAC Address
* MAC Layer (Medium Access Control)
    * Controls how devices gain access
    * Controls permissions for data transmission
* LLC Layer (Logical Link Control)
    * Error Management
    * Multiplexes protocols to allow multiple to exist at the same time
### Network
* IP Address
* The base to transport data over
### Transport
* Most data transfer
* Deals with reliability vs speed tradeoffs
### Session
* Controls "Sessions" (Interactions between two computers)
### Presentation
* Data formatting and translation
* Data encryption/decryption
### Application
* Human Interaction

## ARP (Address Resolution Protocol)
* Used by computers to get a MAC address from a computer with a specific IP address
* A computer asks the entire network for the computer with a specific IP address to respond with their MAC address, usually for further communication

# Configuration
## Routers
### Static Routes
* Static routes tell the router where to send data to reach a certain network, they require
  * The network address of the network you are trying to reach
  * The subnet mask for the target network
  * The next router to send the signal to to reach the target network ("Next Hop")
* You have to enter the static route for all routers to any other subnet that you want it to be able to communicate to
* Entering static routes can be done in the command line of a router with the command  
`{Router Name}(config)#ip route {Target Network} {Subnet Mask} {Next Hop}`
  * This must be done in config mode, to reach config mode enter `enable` and then `config terminal`
### Other Router Config
* Router config needs to be saved for the settings to be the same after it restarts
* Router config can be saved by pressing the `save NVRAM` button in the config menu
* Router ports need to be turned on for them to work, this can be done in the port menu on the top right
* Serial connections between routers act as their own subnetwork
* For RIP, add the network ID of the overall network, not the network of the specific router
* Since the first and last IPs in a subnetwork can't be used for hosts, the router takes the first host ID and end devices have to start at the third

## Non-Router Configuration
* you can check the MAC address table by going into the CLI submenu of the switch and typing show mac-address-table
* Default Gateway can be set in Config > Settings in the device menu
* IP and subnet mask of interfaces on a multi-layer switch can be set in the port name menu in config

# Misc notes
* VLSM - Variable Length Subnet Mask
  * Used to create subnets of different sizes in the same network
* Make sure IP addresses are all correct if something doesn't work
* Simulation mode in Packet Tracer is enabled at the bottom right corner of the screen
* Filters in Simulation mode are set with the edit filters button in the bottom left corner of the screen on the right
* Simulation mode can be used to watch network traffic