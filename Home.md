# MeshBrain
## Summary:
This will be the java overhead for organizing agents connecting to each other over a 'mesh network'. Practical application would be multiple rovers using Xbee radios. If out of range of telemetry or RC control if a plan is in the memory of one the plan can be shared with any agent that comes within range of the xbee. 

## Modules:
### MeshBrain 
- this is the java code that will cover the number crunching and overhead involved in organizing such a cluster of agents. This will include both client and server style code that switches depending on which links are available. If only within range of other agents in the mesh network the xbee link will be used and a "who is in command" handshake will have to take place. 
 
- Comm1 - Telemetry / RC radio links. If using a pixhawk or similar there are two telemetry ports. Comm1 takes over one of these ports for RC or ground station control.

- Comm2 - as mentioned there are two ports for telemetry. The second will be linked to a raspberry pi 2 (or higher).
-- Raspberry pi with wifi dongle
-- XBee mesh network dongle 

- Distributed Plan file - the idea is to share resources such as memory or file space amongst the agents in the net similar to a solaris zfs file system. This means some hot swap functionality will need to be programmed. If not plan's will need to be kept small and at the very least FPV or photo capture would have to be partitioned out.