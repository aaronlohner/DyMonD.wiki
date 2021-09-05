This page summarizes some known issues with the current version of the DyMonD framework and includes some plans for future improvements, including the eventual architecture of the framework.

# Known Issues
### Deserialization Error in Distributed Setup
In a distributed setup, the controller is known to occasionally experience errors when receiving flow data from the sniffer. Below is an example of such an error:

```
Traceback (most recent call last):
  File "script.py", line 362, in <module>
    response = recv_message_test()
  File "/home/alohne/DyMonD/client.py", line 57, in recv_message_test
    data = s.recv(int.from_bytes(size, "big")).decode("utf-8")
UnicodeDecodeError: 'utf-8' codec can't decode byte 0xff in position 1154: invalid start byte
```

If this error occurs when using the standard sniffer, it can be fixed by modifying the line which includes the comment "MAY NEED TO MODIFY IF EXPERIENCING DECODE ERRORS" in the function `recv_message()` in `client.py`. If the error occurs when using sniffer without the deep learning model (see [this section](https://github.com/a-a-lohn/DyMonD/wiki/Additional-Notes#sniffer_no_modelcpp) for more details), it can be fixed by modifying the line which includes the comment "MAY NEED TO MODIFY IF EXPERIENCING DECODE ERRORS" in the function `recv_message_test()` in `client.py`.

If the line to be modified was originally commented out, uncommented it, else vice versa. If the issue persists, alter the sleep time without exceeding 0.02 seconds (beyond which the time it takes to receive incoming messages becomes too long).

### Sniffer Running Time
Currently, the optional argument `-t` for the sniffer script allows the user to specify a length of time for the sniffer to track flows through one component (during live application sniffing) or to read a capture file. This leads to two potential issues:

1. When capturing from a live application, different components will exchange packets at differing rates. By specifying a small length of time for all components, the sniffer may not pick up enough packets necessary to create the full call graph of the monitored application. If the specified time is too long, the workload may terminate before the sniffer visits every component.

2. When capturing from a file, the user should specify the sniffing time in accordance with the number of packets in the file. If the time specified is too short, the sniffer may stop reading and terminate before it reaches the end of the file.

Also, it is not possible for the user to specify more than one command line argument using the sniffer script. This means that when running the sniffer as standalone, the sniffer will always use the default sniffing time of 30 seconds.

### Minimum Packet Threshold
In order for the deep learning model used by the service detector module to function properly, communication flows are only recorded if the sniffer is able to detect at least 100 packets from some source IP address and port being transmitted to a given destination IP address and port. If fewer than 100 packets are detected, then such a flow between components is discarded. This may lead to an incomplete call graph if the application being monitored tends to communicate among the same components using many different ports, or if the sniffer does not stay on a component long enough to collect these 100 packets.

### Protobuf-Tensorflow Integration Conflicts
Without the service detector module in the DyMonD agent, the agent can pass communication flows to the controller using [Google Protocol Buffers](https://developers.google.com/protocol-buffers) (i.e. Protobuf) over TCP. However, the service detector's deep learning model uses [TensorFlow](https://www.tensorflow.org/), which in itself requires the use of Protobuf and conflicts with the above mentioned method of communication. A commented out version of the code exists in the framework for Protobuf communication to be used (including a different bash script called `sniffer-proto.sh` for compilation of the sniffer), but currently, the flows are transmitted from the agent to controller with strings. The controller still uses a Protobuf data structure to organize the incoming flows from the agent. If Protobuf is implemented in the framework in the future, an added requirement would be to install Protobuf for C++ from the [Protobuf release page](https://github.com/protocolbuffers/protobuf/releases).

# Future Improvements
### UI
Instead of running the agent and controller for the framework from the command line, a UI will make user interaction with DyMonD more intuitive. None of the framework's components will be run from the command line.

### Multiple Agents on Distributed Application
Instead of a single agent sniffing all the components of an application all on a single machine, multiple agents will be able to sniff components of a monitored application in parallel and in a distributed setting. The controller will be multithreaded to be able to collect flows and be in constant communication with the agents.

### Continuous Processes
The controller will not only start when activated, but rather be constantly running and waiting for the user to use the framework from the UI. This also means that the controller and agent will not terminate once agents are finished sniffing, but rather wait for further user input.

### Replace Interface Dictionary with Flow Detector Module
The controller relies on a user-defined text file that is used to create a dictionary for mapping network interfaces to IP addresses (`Interfaces1.txt` is used for the YCSB tool, `Interface2.txt` for the TeaStore and `Interface3.txt` for the Sock Shop—note, however, that the entries in these files are unique to each setup of these applications. For instance, after restarting the SockShop, `Interfaces3.txt` would need to be updated with new network interfaces and IP addresses for that setup). This is because the flow detector module, which can obtain the network interface of a component from its IP address, is not yet implemented. The network interface is necessary for the sniffer to monitor a component in the application.

### Ignore Flows on Certain Ports
Certain ports can be ignored by the sniffer when detecting flows, such as standard ports for DNS and SSH. If the sniffer detects any flows through these ports, they can simply be dropped.

### Automatic Updates to Call Graph
The call graph will be updated on the UI frequently throughout the sniffing process. Also, the user will not have to manually input the controller-generated JSON file into the visualization tool; the visualization will be rendered automatically.

# Eventual DyMonD Architecture
[[https://github.com/a-a-lohn/DyMonD/blob/main/images/eventual-architecture.png]]

In its full form, the DyMonD framework will feature a user interface that accepts as input the IP address of the first component in the application to be monitored. This IP will initially be passed to one of several DyMonD agents (only one agent is shown in the diagram as a simplification) via the DyMonD controller. Each agent consists of four modules that are used to ultimately produce a record of communication flows. These flows are detected from packet traffic that is forwarded via the gateway switch located on the same machine as the agent. The flows are sent back to the controller, which determines the next IP address to send to the agent and updates the call graph on the UI. This process continues until there are no new IPs detected from the application (or if the user had set a defined time limit for sniffing), and the call graph ceases to be updated. Also to note is that the monitored application does not have to reside on the same machine as the sniffer: only the gateway switch of the application must be on the same machine as the sniffer.

There are a few elements of the [current architecture](Architecture#Capture-from-Live-Application) for capturing from a live application that differ from this eventual design. To begin with, there is no UI for the user to input the entry IP or to see an updated call graph. Instead, the Webvowl visualization tool currently displays the final call graph. In addition, the flow detector module is not yet implemented as a module in the DyMonD agent, forcing the process of determining network interfaces from IPs to be done in the controller with the help of a user-made dictionary. The sequence diagram below highlights some more differences from the current implementation.

[[https://github.com/a-a-lohn/DyMonD/blob/main/images/eventual-sequence.png]]

As illustrated in this sequence diagram, the controller and agent components are constantly running. The next hop IP is only sent to the agent if one exists, else it is not sent. The loop is broken if/when the user-specified run-time for the controller expires and a final call graph is produced.

For now, the controller must be started by the user with an IP input and only stays running until a JSON file is produced. Also, the agent may be running for an indefinite length of time before the controller is started, but is eventually be terminated by the controller. Only one call graph is produced in the current version of DyMonD and is represented in the Webvowl tool, rather than being constantly updated. Finally, because the Webvowl tool requires the JSON file that is produced by the controller, these two components must be running on the same machine. This currently allows for up to two machines in a distributed setup instead of the eventual three, where the UI will be able to run on a separate machine.