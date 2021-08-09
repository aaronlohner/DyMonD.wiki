Running the DyMonD framework in different modes causes it to behave in significantly different ways (see the [Getting Started](Getting-Started) section for more details). Consequently, it is easiest to understand how these different modes work through different diagrams. The diagrams in the [Capture from Live Application](Architecture#Capture-from-Live-Application) section illustrate the primary mode for DyMonD's functionality most ressemble the diagrams for its eventual architecture (see the [Eventual DyMonD Architecture](Known-Issues-and-Future-Improvements#Eventual-DyMonD-Architecture) for reference). The other modes are included to show some of the other capabilities of the framework. Included as well are sequence diagrams to highlight certain aspects of the framework that are not apparent in the black box architectural diagrams alone.

Note the following items about the black box architectural diagrams:

- Components of the same colour must all run on the same machine in a distributed setup.
- A dashed circle is used to denote a components's internal modules.
- The monitored application consists of several components.
- Red arrows indicate that an input/output is being sent using TCP.

## Capture from Live Application

[[https://github.com/a-a-lohn/DyMonD/blob/main/images/live-architecture.png]]

The controller is started by the user with the IP address of the first component in the monitored application as input. The controller determines which interface corresponds to this IP and future IPs using a dictionary. This dictionary is in the form of a text file and must reside on the same machine as the controller. Once the network interface is determined, it is sent to the agent (often referred to as the "sniffer" in this wiki) which produces the communication flows. This process will continue for a pre-specified length of time before the controller eventually calls its call graph producer module. The module creates a JSON file that can then be used as input to the Webvowl visualization tool, which generates the call graph.

Below is a sequence diagram representing high-level function calls among the DyMonD components in the architecture described above. The monitored application is not part of the DyMonD framework and is not included in any of the sequence diagrams.

[[https://github.com/a-a-lohn/DyMonD/blob/main/images/live-sequence.png]]

The controller begins running once the user starts it up with an IP input and stays running until the JSON file is produced. The next hop IP is only sent to the agent if one exists, else it is not sent. The loop is broken when the user-specified run-time for the controller expires and a final call graph is produced. The agent can be running before the controller is started, but is eventually terminated by the controller.

## Capture from File

Below is a diagram that shows the communications which take place when the framework is run in file mode (i.e. using the `-f` option in `script.py`).

[[https://github.com/a-a-lohn/DyMonD/blob/main/images/file-architecture.png]]

Since there is no application being monitored, there is no need for the hop extractor in this setting; the agent simply reads the capture file. Otherwise, the stucture is the same as for capturing from a live application.

[[https://github.com/a-a-lohn/DyMonD/blob/main/images/file-sequence.png]]

The lack of an application to monitor implies that only one round of communication is needed between the controller and the agent, so there is no loop as seen in the previous sequence diagram.

## Standalone

Standalone mode only uses the sniffer as the DyMonD agent and produces a log of communication flows. It can read packets from a capture file or pick up packets for a network interface in a live application.

[[https://github.com/a-a-lohn/DyMonD/blob/main/images/standalone-architecture.png]]

[[https://github.com/a-a-lohn/DyMonD/blob/main/images/standalone-sequence.png]]

### A Note about Sending Flows: TCP vs Logging

The user can indicate one of two ways for flows to be sent from the agent to the controller: using TCP or using logs (TCP mode or logging mode). The diagrams below show the DyMonD framework when running the controller in **TCP mode** (i.e. omitting the `-l` option for `script.py`). This means that the communication flows are sent from the agent to the controller via TCP, packaged in Protobuf data structures. Having TCP communication allows the controller and agent to run on different machines. In logging mode, the flows are instead written to a temporary log by the agent, the agent notifies the controller that it is done writing, and then the controller updates a master log (the name of this log is the argument to `-l`) with new flows in the temp one. Logging mode can only be run if both the controller and agent have access to the temporary log, which is ensured by the framework by requiring that the controller and agent to be on the same machine.

Regarding the diagrams below, there are two differences that arise if the framework is set to logging mode:
1. **Communication flows** are no longer sent by TCP (but the **next hop interface** and the **network interface** are still sent via TCP even in logging mode).
2. The colours of the different components must be disregarded, since all components must run on one machine.