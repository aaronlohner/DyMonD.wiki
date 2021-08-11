Rough notes:

- int-ip dict
- sniffer running time
- sniffer options
- gateway interface issue
- protobuf-tensorflow

- goal to have sniffer run continously
- ui for controller, also running continuously
- automatic call graph generation for visualization tool

# Eventual DyMonD Architecture

[[https://github.com/a-a-lohn/DyMonD/blob/main/images/eventual-architecture.png]]

In its full form, the DyMonD framework will feature a user interface that accepts as input the IP address of the first component in the application to be monitored. This IP will initially be passed to one of several DyMonD agents (only one agent is shown in the diagram as a simplification) via the DyMonD controller. Each agent consists of four modules that are used to ultimately produce a record of communication flows. These flows are detected from packet traffic circulating among the various components of the monitored application. The flows are sent back to the controller, which determines the next IP address to send to the agent and updates the call graph on the UI. This process continues until there are no new IPs detected from the application (or if the user had set a defined time limit for sniffing) and the call graph ceases to be updated.

There are a few elements of the [current architecture](Architecture#Capture-from-Live-Application) that differ from this eventual design. To begin with, there is no UI for the user to input the entry IP or to see an updated call graph. Instead, the Webvowl visualization tool currently displays the final call graph after a set length of time. In addition, the flow detector module is not yet implemented as a module in the DyMonD agent, forcing the process of determining network interfaces from IPs to be done in the controller with the help of a user-made dictionary. The sequence diagram below highlights some more differences from the current plan.

[[https://github.com/a-a-lohn/DyMonD/blob/main/images/eventual-sequence.png]]

As illustrated in this sequence diagram, the controller and agent components are constantly running. The next hop IP is only sent to the agent if one exists, else it is not sent. The loop is broken if/when the user-specified run-time for the controller expires and a final call graph is produced.

For now, the controller only runs from the point when the user starts it up with an IP input and until the JSON file is produced. The agent may be running for an indefinite length of time before the controller is started, but will eventually be terminated by the controller. Only one call graph is produced in the current version of DyMonD and is represented in the Webvowl tool, rather than being constantly updated. Finally, because the Webvowl tool requires the JSON file that is produced by the controller, these two components must be running on the same machine, allowing for up to two machines in a distributed setup instead of the eventual three.