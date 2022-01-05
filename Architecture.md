Running the DyMonD framework with different settings causes it to behave in significantly different ways (see the [Getting Started](Getting-Started) section for more details). It is easiest to understand how these various setups are implemented through component diagrams.

## 1: Full Framework
### Diagram for the Full DyMonD Framework

[[https://github.com/a-a-lohn/DyMonD/blob/main/images/component1.png]]

### Controller

[[https://github.com/a-a-lohn/DyMonD/blob/main/images/controller1.png]]

Note that the user-specified time, which is not used by the controller and is sent to the agent, is omitted from this diagram for simplicity.

### Agent

[[https://github.com/a-a-lohn/DyMonD/blob/main/images/agent1.png]]

### Explanation

The UI and the visualization tool are hosted on the user's local machine, while the agent and controller may be on different machines. The agent resides on the same machine as the interfaces dictionary file (`Interfaces.csv`) as well as the software switch connecting the components of the monitored application.

The user begins by entering the required information in the UI. The information is then sent to the controller over TCP. The controller passes on the name of the user-entered IP address and the monitoring time to the agent, which determines the network interface corresponding to this IP and future IPs using a dictionary. Once the network interface is determined, the agent monitors application traffic on that interface using its *packet capture* module. The aggregated communication flows are then produced and sent to the *service detector*, where they are updated to include the service type of each flow as well as an indicator of whether it is a client or server, as predicted by a pre-trained deep learning model. The flows subsequently pass through the *performance analyzer*, where performance measures such as throughput and response time are procuced for each detected service. They are then sent over TCP to the controller, where they are used to determine the IP address of the next application component for the agent to monitor. This back and forth process between the controller and agent continues until no new components are detected by the controller's next hop extractor. At this point, the controller uses its call graph producer to create a JSON object that is sent to the user's local machine over TCP. The user then opens the JSON file locally file using the WebVOWL visualization tool, which displays the call graph.

## 2: Command Line
### Diagram for Using DyMonD Framework from Command Line

[[https://github.com/a-a-lohn/DyMonD/blob/main/images/component2.png]]

The colour scheme of the diagram can be interpreted as follows:
- For setting 2.1 (capture from live application), the required interfaces are indicated with blue text rather than red
- For setting 2.2 (capture from file), the required interfaces are indicated with red text rather than blue
- Exactly one of the two interfaces with grey text are required, depending on whether TCP mode or logging mode is being used (see [note below](Architecture#A-Note-about-Sending-and-Storeing-Flows-TCP-vs-Logging))

### A Note about Sending and Storing Flows: TCP vs Logging
In the command line setup, the user can indicate one of two ways for flows to be sent from the agent to the controller: using TCP or using logs (i.e. TCP mode or logging mode). In TCP mode, the flows are sent as bytestrings over TCP and previously unseen ones are stored on the controller using a Protobuf-generated data structure. In logging mode, the flows are instead written to a temporary log by the agent. The agent will then notify the controller when it is done writing, and the controller copies all previously-unseen flows from the temporary log to update a master log which contains all the unique flows.

In a distributed setup, where the controller and agent run on different machines, TCP mode is mandatory. If the controller and agent are on the same machine, either mode can be used.

### 2.1: Capture from Live Application
This setup is very similar to the [full framework setup](Architecture#Full-Framework), except that there is no UI and the user can now configure the mode in which communications are sent from the agent to controller. If the user chooses TCP mode, the agent host address should be specified (else default is localhost), and if logging mode is chosen, the user can give a name for the log file that will contain all the flows (else a default name is chosen). The mode is then communicated from the controller to the agent and the communication flows are sent back and stored using the specified mode.

### 2.2: Capture from File
The diagrams for the controller and agent can be further simplified for this setup.

#### Controller

[[https://github.com/a-a-lohn/DyMonD/blob/main/images/controller2.2.png]]

Note that the user-specified time as well as required/provided interfaces relating to the mode of sending flows (i.e. *agent host address*, *name of communication flows log file* and *mode*) are omitted from this diagram for simplicity.

#### Agent

[[https://github.com/a-a-lohn/DyMonD/blob/main/images/agent2.2.png]]

#### Explanation
Setup 2.2 is essentially a simplified version of setup 2.1. After the agent receives the name of the capture file from the controller, the agent simply reads the capture file and sends back the communication flows. The capture file must reside on the same machine as the agent. Since no application is being monitored, the interfaces dictionary is not necessary. For the same reason, the controller does not use its next hop extractor. Instead, it produces the call graph file immediately after receiving the communication flows from the agent.

## 3: Standalone
### Diagram for Using DyMonD Framework in Standalone Setup

[[https://github.com/a-a-lohn/DyMonD/blob/main/images/agent3.png]]

The colour scheme of the diagram can be interpreted as follows:
- For capture from a live application, the interfaces and components that are used are indicated with blue text, while red text can be disregarded
- For capture from a file, the required interfaces are indicated with red text, while interfaces and components with blue text can be disregarded

### Explanation
The standalone setup only uses the agent and produces a log of communication flows called `log.txt` in the `logs` folder. It can read packets from a capture file or pick up packets for one component of a monitored application.