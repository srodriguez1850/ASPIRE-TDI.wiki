## Connecting to the Task Delegation Interface

Connecting to the TDI is simple, and can be done by following these steps:
1. Open a socket, connect to the IP address of the machine running ROS (e.g. 192.168.1.x) on port 4000.
2. Send the string "SYN\n" over the socket. The TDI will respond with the string "SYN_ACK\n".
3. Respond to the SYN-ACK by sending a final "ACK\n".
4. Send your commands; the TDI is ready to receive.
The 3-way handshake is done in addition to establishing the socket connection, as the TDI ensures that the connecting application is a valid client.

## Sending Commands

After a successful connection, the TDI will accept commands in the format of:
```
cmd:<command>/nargs:<number of arguments>/arg1:<first argument>/arg2:<second argument>/.../argn:<nth argument>
```
* cmd: the string identifier for the Action to be executed.
* nargs: number of arguments
* argn: argument (number: integer or double, or a string)

The number and types of arguments will depend on the Action that is desired to be executed.