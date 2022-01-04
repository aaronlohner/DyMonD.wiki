# Sending Data
## Send Data from Controller to Agent
The only time the controller sends to data to the agent is at the beginning of an application monitoring / capture file reading session. The function used to send data from the controller is `send_mesg()` in `client.py`, however, this function is not called directly from the main controller script, `controller.py`. Instead, it is called indirectly through the `sniff()` function.

On the agent side, each piece of data sent using `send_mesg()` is received indivually with a call to `receive_message()` made in the `agent.cpp` script.

To add more data to be sent at the beginning of each call to the agent:
- Controller side: Make more calls to `send_mesg()` in the `sniff()` function
- Agent side: Accept the new data with more calls to `receive_message()` in the `agent.cpp` script

### Example: Controller to Agent
Here is how we would add the string `"hello world!"` to the current payload being sent from controller to agent.
- Add the following lines at the end of the `sniff()` function in `client.py`:
    ```python
    sleep(0.2)
    send_message("hello world!")
    ```
- `agent.cpp`:
    - Create a new variable `char hello[64]` (see around line 483)
    - Add the following line after receiving previous data from agent (see around line 525):
        ```cpp
        receive_message(hello, true);
        ```

## Send Data from Agent to Controller
The agent sends data to the controller when the specified time for it to monitor an application component or to read a capture file is up. When this occurs, the main agent script, `agent.cpp`, iterates through `flowarray`, an iterable global variable of type `vector<struct flow*>` that stores all the flow information from the completed monitoring session. On each iteration, the method `add_to_flow_array()` from `server.cpp` is called. One call to this method makes use of three global variables to send bytestrings of limit size (1380 bytes). It ultimately appends all the fields of a `struct flow*` object to the string `flow_string`. When the method is called again on a new `struct flow*`, it will continue to append its fields to the same string (`flow_string`) unless it exceeds the byte size limit. In this case, the flows from previous calls to the method will be sent to the controller by calling `send_message()` from inside `add_to_flow_array()`. The new flow will be appended to the now-emptied string `flow_string`. Once the agent has iterated through all the flows in `flowarray`, any remaining flows that have not yet been sent to the controller are then sent with one last call to `send_message()` directly from the `agent.cpp` script.

On the controller side, each bytestring is received individually using the `recv_message()` function defined in `client.py`. The function expects the bytestring to follow a specified format, with its length in the first four bytes followed by a series of flows, with one flow per line. In order to store the incoming flows, the Flow and FlowArray datatypes are used. A Flow is created by passing the values stored in a line of the bytestring as its parameters, and it is then appended to a FlowArray. The Flow and FlowArray data structures are generated with Protobuf. They are first defined in `protos/sniffed_info.proto` and then created in Python by running the `protos.sh` script.

To add more data to be sent with each flow:
- Controller side: Update definition of `Flow` in `protos/sniffed_info.proto`, rerun `protos.sh`, and assign new fields in the `recv_message()` function of `client.py`
- Agent side: Add more data to `flow_string` in `server.cpp`

The controller only expects to receive flow messages from the agent. To add more data to be sent in general (i.e. not just flow messages), similar but new functions would have to be defined for both the agent and the controller.
- Controller side:
    - Define new messages in `protos/sniffed_info.proto` and rerun `protos.sh`
    - Import the newly defined message objects into the `client.py` script (see around line 4)
    - Define new function(s) to accept incoming messages (similar to `recv_message()` in `client.py`) and call them at appropiate instances in `controller.py`
- Agent side: Define new method(s) to send messages (similar to `send_message()` or `send_message_test()`) in `agent.cpp` and call them at appropriate instances in `agent.cpp`

### Example: Agent to Controller
Here is how we would add the string `"hello world!"` to a flow message and send it from agent to controller.
- Add the following line at the end of the Protobuf `Flow` message in `sniffed_info.proto`:
    ```
    string hello_world = X; // (where X is equal to the value assigned to the last attribute in this message plus one)
    ```
- Run the command `./protos.sh` to recompile the definition for Flow objects in Python
- Add the following line to the `recv_message` function in `client.py` immediately above `msg.flows.append(flow)`:
    ```python
    flow.hello_world = line([X-1]) # (where X is the same variable used above in sniffed_info.proto)
    ```
- `server.cpp`:
    - Replace the line `flow_last.append(to_string(RST)).append("\n");` with `flow_last.append(to_string(RST)).append(" ");` in `add_to_flow_array()`
    - Add the following line immediately above `flow_string.append(flow_last);` in `add_to_flow_array()`:
        ```cpp
        flow_last.append("hello world!").append("\n");
        ```

# Miscellaneous
## Ignore Flows on Certain Ports
Certain ports, such as standard ports for DNS and SSH, can be ignored by the controller when determining the next IP address to send to the agent. Whenever a call is made to the `next_hop_extractor()` function in `controller.py`, the parameter `blacklisted_ips` (which is currently unused) should contain the list of IP addresses to disregard.

## Debug Model Predictions for Flows
To view the string that is sent to the model, see the comment around line 598 of `agent.cpp`. To view the model predictions scores, see `predictions.txt` generated by `agent.cpp` around line 612.

## Manually Obtain Interface-IP Pair
The output values for the `get_mapping.sh` script can be achieved through the following steps:

1. Run:

    ```
    sudo docker exec -it CONTAINER_NAME ip a
    ```

    `CONTAINER_NAME` should be replaced accordingly. A sample output of this command looks like this:

    [[https://github.com/a-a-lohn/DyMonD/blob/main/images/grab_ip.png]]


    The output should be two interfaces: the loopback interface and a second interface written in the format of `<STRING>@<LETTERS><NUMBER>`, as seen in the red box. The value in the green box corresponds to the container's IP address.

    Note: An alternative to this command is to run:

    ```
    sudo docker exec -it CONTAINER_NAME cat /sys/class/net/eth<{`ETH_NUM`}>/iflink
    ```

    `CONTAINER_NAME` should be replaced accordingly. `ETH_NUM` can be 0 or 1, however, 0 is more common.  This will output a number that should be used as the `NUMBER` value in the following step.

2. Run:

    ```
    ip a|grep ^NUMBER
    ```
    
    `NUMBER` corresponds to the same number from the red box above. A sample output of this command is:

    [[https://github.com/a-a-lohn/DyMonD/blob/main/images/grab_interface2.png]]

    The portion surrounded by the red box corresponds to the name of the network interface for the container.
