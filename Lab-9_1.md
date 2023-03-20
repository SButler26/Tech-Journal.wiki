# Summary
Use static routing to connect networks and learn how it works

# Notes
* Static routes tell the router where to send data to reach a certain network, they require
  * The network address of the network you are trying to reach
  * The subnet mask for the target network
  * The next router to send the signal to to reach the target network ("Next Hop")
* You have to enter the static route for all routers to any other subnet that you want it to be able to communicate to
* Entering static routes can be done in the command line of a router with the command  
`{Router Name}(config)#ip route {Target Network} {Subnet Mask} {Next Hop}`
  * This must be done in config mode, to reach config mode enter `enable` and then `config terminal`