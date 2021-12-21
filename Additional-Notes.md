These notes are not directly related to the DyMonD framework, but may still be helpful when running certain workloads on the McGill University nodes.

## YCSB Workload
- Setup on `compute-04`.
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
- Setup on `node-02`.
- Command to install workload:

    ```
    sudo docker-compose -f ./docker-compose_default.yaml up -d
    ```

- Use two shells to run the workload, one for the load generator and one for the director.
    - In first shell, enter the Docker container and run the load generator:
        
        ```
        sudo docker exec -it generator bash
        java -jar httploadgenerator.jar loadgenerator
        ```

    - In the second shell, run the director (the IP address corresponds to that of the generator and may need to be replaced if the Docker container was restarted):
    
        ```
        java -jar httploadgenerator.jar director -s 172.20.0.2 -a ./low.csv -l ./teastore_browse.lua -t 2
        ```

        - Must run this command in a directory which contains `low.csv` and `teastore_browse.lua` (may need to the change IP address in `teastore_browse.lua` if webui Docker container was restarted).
        - Workload runtime can be lengthened by duplicating the records in `low.csv`.
        - `-t`: specifies how many client threads to spawn

## SockShop Workload
- Setup on `node-02`.
- To start up workload containers:
    
    ```
    sudo docker start docker-compose_queue-master_1 docker-compose_orders_1 docker-compose_payment_1 docker-compose_orders-db_1 docker-compose_catalogue-db_1 docker-compose_carts-db_1 docker-compose_front-end_1 docker-compose_carts_1 docker-compose_user-db_1 docker-compose_user_1 docker-compose_catalogue_1 docker-compose_edge-router_1 docker-compose_shipping_1 docker-compose_rabbitmq_1
    ```

- To run workload:
    
    ```
    sudo docker run --net=host weaveworksdemos/load-test -h localhost -r 10000 -c 2
    ```

    - `-r`: specify number of requests (increase this value to increase workload runtime).
    - `-c`: specify number of clients to be spawned (decrease this value to increase workload runtime).

## `agent_no_model.cpp`
`agent_no_model.cpp` sends a string to the controller over TCP (in addition to the regular flow information). The string is written to a file called `model_string.txt` in the `logs` folder by the controller. If sniffing a live application, the file will separate the strings obtained from each component with newlines and the words "Next flow".

To use this mode, `agent_no_model.sh` must be used to compile the agent instead. Also, `controller.py` must be run in TCP mode and with the `-t` flag (and this flag should *only* be used when running the `agent_no_model.cpp` executable).

## Miscellaneous
- LAN addresses for McGill nodes (the address of the node running the agent should be specified by the controller using the `-H` option in a distributed setup):
    - `node-02`: 10.0.1.22
    - `compute-04`: 10.0.1.54
- To monitor packets for a specific interface:

    ```
    sudo tcpdump -i <interface> -w <output.pcap>
    ```

    - If using this command to compare with packets detected by agent, be sure to only allow it to run for the same duration as the agent on the specified network interface.

- To filter through a Docker container, can run a command like:

    ```
    sudo docker inspect CONTAINER_ID | grep "IP" | head -n30
    ```
- Switch image in eventual architecture diagram source: https://www.pngegg.com/en/png-ezxew

## Manually fetch interface-IP mapping

    1. Display the names of the running Docker containers in the application with:

        ```
        sudo docker ps
        ```
    
    2. For each container that is part of the application:

        1. Run:

            ```
            sudo docker exec -it <CONTAINER_NAME> ip a
            ```

            `CONTAINER_NAME` should be replaced accordingly. A sample output of this command looks like this:

            [[https://github.com/a-a-lohn/DyMonD/blob/main/images/grab_ip.png]]


            The output should be two interfaces: the loopback interface and a second interface written in the format of `<STRING>@<LETTERS><NUMBER>`, as seen in the red box. The value in the green box corresponds to the container's IP address.

            Note: An alternative to this command is to run:

            ```
            sudo docker exec -it <CONTAINER_NAME> cat /sys/class/net/eth<{`ETH_NUM`}>/iflink
            ```

            `CONTAINER_NAME` should be replaced accordingly. `ETH_NUM` can be 0 or 1, however, 0 is more common.  This will output a number that should be used as the `<NUMBER>` value in the following step.
        
        2. Run:

            ```
            ip a|grep ^<NUMBER>
            ```
            
            `<NUMBER>` corresponds to the same number from the red box above. A sample output of this command is:

            [[https://github.com/a-a-lohn/DyMonD/blob/main/images/grab_interface2.png]]

            The portion surrounded by the red box corresponds to the name of the network interface for the container.

        3. Ensure the `InterfacesX.txt` file contains one line with both the network interface and IP address found above. If the newly found IP address is already present on a line with a different interface, replace the interface with the one found above.


## Adding new protobuf params