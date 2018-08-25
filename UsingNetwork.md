# Using network

GAMA provides features to allow agents to communicate with other agents through network and to exchange messages of various types (from simple number to agents). To this purpose, the `network` skill should be used on agents intending to use these capabilities.

Notice in this communication, roles are asymetric: the simulations should contain a server and some clients to communicate. Message exchanges are made between through this server. 3 protocols are supported (TCP, UDP and MQTT):
* when we use the TCP or UDP protocol: one agent of the simulation is the server and the other ones are the clients.
* when we use the MQTT protocol: all the agents are clients and the server is an external software.


## Disclaimer

**In all the model using network communication, the server should be launched before the clients.**
As a consequence, when TCP or UDP protocols are used, a model creating a server agent should always be run first. Using MQTT protocol, the external software server should be launched before running any model using it.

## Declaring a network species

To create agents able to communicate through a network, their species should have the skill `network`:
```
species Networking_Client skills: [network] {
   ...
}
```

## Creation of a network agent

The network agents 


