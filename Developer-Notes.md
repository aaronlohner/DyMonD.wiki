These notes are not all directly related to the DyMonD framework, but may still be helpful when running certain workloads on the McGill University nodes in the `bmj-cluster`.

# Workloads
## YCSB Workload
- Application URL: https://github.com/brianfrankcooper/YCSB
- Existing setup on `compute-04`
- Must always clear Memcache before each run of the workload using the following commands (the IP address corresponds to that of the Memcache and may need to be replaced if the Docker container was restarted):
    ```
    telnet 172.17.0.2 11211
    flush_all
    quit
    ```
- Enter the Docker container to run the workload and run it:
    ```
    sudo docker exec -it ycsbclient bash
    cd YCSBCLIENT/bin
    ./ycsb run jdbc  -P ../workloads/workloadc  -p jdbc.driver=com.mysql.jdbc.Driver  -p db.url=jdbc:mysql://172.16.1.8:3306/YCSB  -p db.user=root  -p db.passwd=root  -s  -threads 20  -target 0  -p measurementtype=timeseries  -p timeseries.granularity=20000
    ```

## TeaStore Workload
- Application URL: https://github.com/DescartesResearch/TeaStore
- Existing setup on `node-02`
- Command to install workload:
    ```
    sudo docker-compose -f ./docker-compose_default.yaml up -d
    ```
- Use two shells to run the workload, one for the load generator and one for the director
    - In first shell, enter the Docker container and run the load generator:
        ```
        sudo docker exec -it generator bash
        java -jar httploadgenerator.jar loadgenerator
        ```
    - In the second shell, run the director (the IP address corresponds to that of the generator and may need to be replaced if the Docker container was restarted):
        ```
        java -jar httploadgenerator.jar director -s GENERATOR_IP -a ./PATH/TO/WORKLOAD -l ./PATH/TO/teastore_browse.lua -t 2
        ```
        - `-t`: specifies how many client threads to spawn
        - Replace GENERATOR_IP with the IP of the Docker container for the generator (e.g. `172.20.0.2`)
        - The workload files (`low.csv`, `low2.csv`, and `increasingMedIntensity.csv`) could be found in `/home/alohne/` on `node-02`
            - Running `low2.csv` is equivalent to running `low.csv` twice
        - The IP address in `teastore_browse.lua` should correspond to that of the Docker container for the WebUI
- To view the TeaStore WebUI, in a browser
    1. ssh into the node hosting the TeaStore using the IP address of the WebUI. For example, assuming the WebUI is at IP `172.20.0.4` on `node-02`, run:
    ```
    ssh -L 8080:172.20.0.4:8080 node-02
    ```
    2. Visit `http://localhost:8080`

## SockShop Workload
- Application URL: https://microservices-demo.github.io
- Existing setup on `node-02`
- To start up workload containers:
    ```
    sudo docker start docker-compose_queue-master_1 docker-compose_orders_1 docker-compose_payment_1 docker-compose_orders-db_1 docker-compose_catalogue-db_1 docker-compose_carts-db_1 docker-compose_front-end_1 docker-compose_carts_1 docker-compose_user-db_1 docker-compose_user_1 docker-compose_catalogue_1 docker-compose_edge-router_1 docker-compose_shipping_1 docker-compose_rabbitmq_1
    ```

- To run workload:
    
    ```
    sudo docker run --net=host weaveworksdemos/load-test -h localhost -r 10000 -c 2
    ```

    - `-r`: Specify number of requests (increase this value to increase workload runtime)
    - `-c`: Specify number of clients to be spawned (decrease this value to increase workload runtime)
    - Note: Specifying `-r 10000 -c 2` will cause the workload to run for approximately two minutes

# Sending Data
## Send Data from Controller to Agent
The only time the controller sends to data to the agent is at the beginning of an application monitoring / capture file reading session. The function used to send data from the controller is `send_mesg()` in `client.py`, however, this function is not called directly from the main controller script, `controller.py`. Instead, it is called indirectly through the `sniff()` function.

On the agent side, each piece of data sent using `send_mesg()` is received indivually with a call to `receive_message()` made in the `agent.cpp` script.

To add more data to be sent at the beginning of each call to the agent:
- Controller side: Make more calls to `send_mesg()` in the `sniff()` function
- Agent side: Accept the new data with more calls to `receive_message()` in the `agent.cpp` script

## Send Data from Agent to Controller
The agent sends data to the controller when the specified time for it to monitor an application component or to read a capture file is up. When this occurs, the main agent script, `agent.cpp`, iterates through `flowarray`, an iterable global variable of type `vector<struct flow*>` that stores all the flow information from the completed monitoring session. On each iteration, the method `add_to_flow_array()` from `server.cpp` is called. One call to this method makes use of three global variables to send bytestrings of limit size (1380 bytes). It ultimately appends all the fields of a `struct flow*` object to the string `flow_string`. When the method is called again on a new `struct flow*`, it will continue to append its fields to the same string (`flow_string`) unless it exceeds the byte size limit. In this case, the flows from previous calls to the method will be sent to the controller by calling `send_message()` from inside `add_to_flow_array()`. The new flow will be appended to the now-emptied string `flow_string`. Once the agent has iterated through all the flows in `flowarray`, any remaining flows that have not yet been sent to the controller are then sent with one last call to `send_message()` directly from the `agent.cpp` script.

On the controller side, each bytestring is received individually using the `recv_message()` function defined in `client.py`. The function expects the bytestring to follow a specified format, with its length in the first four bytes followed by a series of flows, with one flow per line. In order to store the incoming flows, the Flow and FlowArray datatypes are used. A Flow is created by passing the values stored in a line of the bytestring as its parameters, and it is then appended to a FlowArray. The Flow and FlowArray data structures are generated with Protobuf. They are first defined in `protos/sniffed_info.proto` and then created in Python by running the `protos.sh` script.

To add more data to be sent with each flow:
- Controller side: Update definition of `Flow` in `protos/sniffed_info.proto` and rerun `protos.sh`
- Agent side: Add more data to `flow_string` in `server.cpp`

To add more data to be sent in general:
- Controller side: Define new messages in `protos/sniffed_info.proto` and rerun `protos.sh`
- Agent side: Add appropriate calls to `send_message()` (or a variation of this method) in `agent.cpp`

# Miscellaneous
- LAN addresses for McGill nodes (the address of the node running the agent should be specified by the controller using the `-H` option in a distributed setup):
    - `bmj-cluster.cs.mcgill.ca`: 132.206.55.112
        - `node-02`: 10.0.1.22
        - `node-ovs`: 10.0.1.36
- Port mappings: The following ports from `bmj-cluster.cs.mcgill.ca` are mapped to ports on nodes within the cluster
    - 12290 mapped to `node-02:8000`
    - 13680 mapped to `node-ovs:8000`
    - 15480 mapped to `compute-04:15480`
- If running agent on `node-02`, make sure to avoid using the conda environment to have the correct dependencies
    - If command line prompt starts with `(base)`, enter the command `conda deactivate`
- If running controller on `node-ovs`, make sure to use the conda environment to have the correct to dependencies
- To monitor packets for a specific interface:

    ```
    sudo tcpdump -i INTERFACE -w OUTPUT
    ```

    - If using this command to compare its output with packets detected by the agent, be sure to only allow it to run for the same duration as the agent on the specified network interface.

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
