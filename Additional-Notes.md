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
        java -jar httploadgenerator.jar director -s 172.20.0.9 -a ./low.csv -l ./teastore_browse.lua -t 2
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

## `sniffer_no_model.cpp`
`sniffer_no_model.cpp` sends a string to the controller over TCP (in addition to the regular flow information). The string is written to a file called `model_string.txt` in the `logs` folder by the controller. If sniffing a live application, the file will separate the strings obtained from each component with newlines and the words "Next flow".

To use this mode, `sniffer_no_model.sh` must be used to compile the sniffer instead. Also, `script.py` must be run in TCP mode and with the `-t` flag (and this flag should *only* be used when running the `sniffer_no_model.cpp` executable).

## Miscellaneous
- LAN addresses for McGill nodes (the address of the node running the sniffer should be specified by the controller using the `-H` option in a distributed setup):
    - `node-02`: 10.0.1.22
    - `compute-04`: 10.0.1.54
- To monitor packets for a specific interface:

    ```
    sudo tcpdump -i <interface> -w <output.pcap>
    ```

    - If using this command to compare with packets detected by sniffer, be sure to only allow it to run for the same duration as the sniffer on the specified network interface.

- To filter through a Docker container, can run a command like:

    ```
    sudo docker inspect CONTAINER_ID | grep "IP" | head -n30
    ```
- Switch image in eventual architecture diagram source: https://www.pngegg.com/en/png-ezxew