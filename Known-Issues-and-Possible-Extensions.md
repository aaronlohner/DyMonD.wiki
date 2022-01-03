This page summarizes some known issues with the current version of the DyMonD framework and includes possible extensions of this framework.

# Known Issues
### Agent Running Time
Currently, the optional argument `-t` for the agent script allows the user to specify a length of time for the agent to track flows through one component (during live application monitoring) or to read a capture file. This leads to two potential issues:

1. When capturing from a live application, different components will exchange packets at differing rates. By specifying a small length of time for all components, the agent may not pick up enough packets necessary to create the full call graph of the monitored application. If the specified time is too long, the workload may terminate before the agent visits every component.

2. When capturing from a file, the user should specify the sniffing time in accordance with the number of packets in the file. If the time specified is too short, the agent may stop reading and terminate before it reaches the end of the file.

Also, it is not possible for the user to specify more than one command line argument using the agent script. This means that when running the agent as standalone, the agent will always use the hardcoded sniffing time of 30 seconds.

### Minimum Packet Threshold
In order for the deep learning model used by the service detector module to function properly, communication flows are only recorded if the agent is able to detect at least 100 packets from some source IP address and port being transmitted to a given destination IP address and port. If fewer than 100 packets are detected, then such a flow between components is discarded. This may lead to an incomplete call graph if the application being monitored tends to communicate among the same components using many different ports, or if the agent does not stay on a component long enough to collect these 100 packets.

### Protobuf-Tensorflow Integration Conflicts
Without the service detector module in the DyMonD agent, the agent can pass communication flows to the controller using [Google Protocol Buffers](https://developers.google.com/protocol-buffers) (i.e. Protobuf) over TCP. However, the service detector's deep learning model uses [TensorFlow](https://www.tensorflow.org/), which in itself requires the use of Protobuf and conflicts with the above mentioned method of communication. A commented out version of the code exists in the framework for Protobuf communication to be used (including a different bash script called `agent-proto.sh` for compilation of the agent), but currently, the flows are transmitted from the agent to controller with bytestrings. The controller still uses a Protobuf data structure to organize the incoming flows from the agent. If Protobuf is implemented in the framework in the future, an added requirement would be to install Protobuf for C++ from the [Protobuf release page](https://github.com/protocolbuffers/protobuf/releases).

### Manual Input to Visualization
The WebVOWL visualization tool used with the DyMonD framework does not allow the controller-generated JSON file to be rendered automatically upon completion of the monitoring process, which is why the user has to manually open the file.

### Deserialization Error in Distributed Setup
Note: Since moving controller setup from `compute-04` to `node-ovs` in `bmj-cluster`, this issue has **not** occurred.

In a distributed setup, the controller is known to occasionally experience errors when receiving flow data from the agent. Below is an example of such an error:

```
Traceback (most recent call last):
  File "controller.py", line 362, in <module>
    response = recv_message_test()
  File "/home/alohne/DyMonD/client.py", line 57, in recv_message_test
    data = s.recv(int.from_bytes(size, "big")).decode("utf-8")
UnicodeDecodeError: 'utf-8' codec can't decode byte 0xff in position 1154: invalid start byte
```

This error can be fixed by modifying the line which includes the comment "MAY NEED TO MODIFY IF EXPERIENCING DECODE ERRORS" in the function `recv_message()` in `client.py`. If the line to be modified was originally commented out, uncommented it, else vice versa. If the issue persists, alter the sleep time without exceeding 0.02 seconds (beyond which the time it takes to receive incoming messages becomes too long).

# Possible Extensions
### Multiple Agents on Distributed Application
Instead of a single agent sniffing all the components of an application all on a single machine, multiple agents could to monitor components of an application in parallel and in a distributed setting. The controller can be multithreaded to be able to collect flows and be in constant communication with the agents. This would also eliminate the need to specify the agent host in the `ui_server.py` script: instead, the controller would automatically discover the various agents monitoring the application components. 

### Replace Interface Dictionary with Flow Detector Module
The controller relies on a user-defined text file that is used to create a dictionary for mapping network interfaces to IP addresses. This can be replaced with a flow detector module, which obtains the network interface of a component from its IP address. The network interface is necessary for the agent to monitor a component in the application.

### Automatic Updates to Call Graph
The call graph could be updated frequently throughout the monitoring process, should a different visualization tool be used which allows the call graph to be rendered automatically (see [known issue](Known-Issues-and-Possible-Extensions#Manual-Input-to-Visualization) above).