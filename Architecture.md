Running the DyMonD framework with different settings causes it to behave in significantly different ways (see the [Getting Started](Getting-Started) section for more details). It is easiest to understand how these various setups are implemented through diagrams. The diagrams in the [Capture from Live Application](Architecture#Capture-from-Live-Application) section below most ressemble the diagrams for the DyMonD framework's eventual architecture (see the [Eventual DyMonD Architecture](Known-Issues-and-Future-Improvements#Eventual-DyMonD-Architecture) for reference).

Note the following items about the black box architectural diagrams presented below:

- Components (represented by rectangles) of the same colour must all run on the same machine in a distributed setup.
- Elements within a dashed circle attached to a component denote that component's internal modules.
- The *monitored application* consists of several components but is represented as a single one as a simplification.
- Red arrows indicate that an input/output is being sent over TCP.

## Capture from Live Application
[[https://github.com/a-a-lohn/DyMonD/blob/main/images/live-architecture.png]]

The controller is started by the user with the IP address of the first component in the monitored application as input. The controller determines which network interface corresponds to this IP and future IPs using a dictionary. This dictionary is in the form of a text file and must reside on the same machine as the controller. Once the network interface is determined, it is sent to the agent (often referred to as the "sniffer" in this wiki), which produces the communication flows. The controller uses the communication flows to determine the next interface to sniff using its hop extractor module. This back and forth process between the controller and agent will continue until no new interfaces are detected by the hop extractor. At this point, the controller calls its call graph producer module. The module creates a JSON file that can then be used as input to the Webvowl visualization tool, which generates the call graph.

Below is a sequence diagram representing high-level function calls among the DyMonD components in the architecture described above. Note that the monitored application is not part of the DyMonD framework and is not included in any of the sequence diagrams.

[[https://github.com/a-a-lohn/DyMonD/blob/main/images/live-sequence.png]]

The controller begins running once the user starts it up with an IP input and stays running until the JSON file is produced. The next hop interface is only sent to the agent if one exists, else it is not sent. The loop is broken when no new interfaces are detected by the hop extractor, and a final call graph is produced by manually passing the JSON output into the Webvowl tool. The agent starts running before the controller is started, but is eventually terminated by the controller.

## Capture from File
Below is a diagram that shows the communications which take place when the framework sniffs packets from a file rather than monitors a live application.

[[https://github.com/a-a-lohn/DyMonD/blob/main/images/file-architecture.png]]

The user inputs the name of the capture file to be sniffed. Other than that, the only difference from the previous architectural diagram is the omission of the next hop extractor: since there is no application being monitored, the agent simply reads the capture file and there is no need for the hop extractpr module.

[[https://github.com/a-a-lohn/DyMonD/blob/main/images/file-sequence.png]]

The lack of an application to monitor implies that only one round of communication is needed between the controller and the agent, so there is no loop as seen in the sequence diagram in the previous section.

### A Note about Sending Flows: TCP vs Logging
The user can indicate one of two ways for flows to be sent from the agent to the controller: using TCP or using logs (i.e. TCP mode or logging mode). The diagrams in the two sections above show the DyMonD framework when running the controller in **TCP mode** (i.e. omitting the `-l` option for `script.py`). Having TCP communication allows the controller and agent to run on different machines, so this mode is mandatory in a distributed setup. In logging mode, the flows are instead written to a temporary log by the agent. The agent will then notify the controller when it is done writing, and the controller updates a master log (the name of this log is the argument to `-l`) with new flows. Logging mode can only be run if both the controller and agent have access to the temporary log, which is ensured by the framework by requiring that the controller and agent be on the same machine for this mode.

Regarding all the diagrams above, there are two differences that arise if the DyMonD framework is set to logging mode rather than the default TCP mode:
1. **Communication flows** are no longer sent via TCP (but the **next hop interface** and the **network interface** *are* still sent via TCP).
2. The **colours** of the different components of the DyMonD framework must be disregarded, since all of the framework's components must run on one machine.

## Standalone
The standalone setup only uses the sniffer and produces a log of communication flows called `log.txt` in the `logs` folder. It can read packets from a capture file or pick up packets for a network interface in a live application.

[[https://github.com/a-a-lohn/DyMonD/blob/main/images/standalone-architecture.png]]

[[https://github.com/a-a-lohn/DyMonD/blob/main/images/standalone-sequence.png]]