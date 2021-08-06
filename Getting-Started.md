The DyMonD framework can either be run one machine or distributed over two machines, one for sniffing and one for the controller and visualization tool (see the wiki section on [Architecture](Architecture) for more details). For each machine intended to run a component of the framework, clone this repository and ensure that the proper requirements below are respected before running it.

# Requirements
- **OS:** The DyMonD framework is meant to be run on Linux machines.
- **Protobuf:** One of the methods of communication used between the sniffing tool and the controller is by using [Google Protocol Buffers](https://developers.google.com/protocol-buffers). On all machines running DyMonD, Protobuf 3.x for C++ and Python should be installed from the [release page](https://github.com/protocolbuffers/protobuf/releases) (note that the `protobuf-all-3.*` release can be installed instead of the individual `protobuf-cpp-3.*` and `protobuf-python-3.*` releases).
- **C++:** The sniffer tool is compiled using g++ with the following external libraries:
    - [`pcap`](https://askubuntu.com/questions/347788/how-can-i-install-libpcap-header-files-on-ubuntu-12-04) (likely already installed)
    - [`boost`](https://stackoverflow.com/questions/12578499/how-to-install-boost-on-ubuntu) (`boost_filesystem` and `boost_system` needed)
    - [`pthread`](https://askubuntu.com/questions/453860/unable-to-locate-package-pthread) (likely already installed)
    - [`protobuf`](https://github.com/protocolbuffers/protobuf/tree/master/src)
- **Python:** The controller requires Python version 3.5.2 or higher as well as `protobuf` from PyPI

# Run DyMonD with Controller
The primary way to run DyMonD is by using all three components. The controller tells the sniffer to run in one of two modes: file mode (i.e. read packets from a capture file) or interface mode (i.e. sniff a live application using network interfaces). The results are reported to the controller where the data is analyzed, and then it is sent to the visualization tool to produce the call graph. Below are the step-by-step procedures for running the sniffer in the two different modes.

## Capture from File
1. Open the `DyMonD` repository in two shell windows. The first shell will be used to run the sniffer and the second shell will run the controller.
2. If this is the first time the tool is being run, create a folder called `captures` in the root of the repository on the machine where the sniffer is to be run. Ensure that the capture (`*.pcap`) file to be sniffed is located within this folder.
3. In the first shell, compile and run the sniffer with:
    
    ```
    ./sniffer.sh [-t SECONDS]
    ```
    
    The `-t` flag is used to indicate how long the sniffer will sniff (defaults to 30 seconds).

    Note 1: Before running this command, it may be necessary to change permission settings of the sniffer bash script after cloning/pulling the repository with:

    ```
    chmod 750 sniffer.sh
    ```

    Note 2: For subsequent runs, if no changes are made to the source code and no recompilation is needed, the sniffer can be run with:

    ```
    sudo ./sniffer [-t SECONDS]
    ```

4. In the second shell, if this is the first time the tool is being run and a distributed
setup is being used, first run the following command (it may be necessary to change permission settings prior to running this command):

    ```
    ./protos.sh
    ```

    For all runs, execute the controller script with:

    ```
    python3 script.py -f FILE [-H HOST | -l [LOG]] [-o OUTPUT]
    ```

    - `-f`: Replace `FILE` with the name of the capture file, including the file extension.
    
    - `-H`: If the sniffer is running on a different machine than the controller, specify the address of the sniffer host, else omit this argument.
    
    - `-l`: If running in log mode as opposed to TCP mode (read more about this in the [Architecture](Architecture) section), use the `-l` flag and optionally specify the name of the log file (uses `log.txt` if no argument is specified).
    
    - `-o`: Indicate a specific name of the output file with an argument of the form `*.json` (defaults to `out.json` if option is not used).

    Note: For more details on the available optional arguments for the controller, run:

    ```
    python3 script.py -h
    ```

5. Use the generated output file as input to the visualization tool to see the call graph. See the [Generate Call Graph](Getting-Started#Generate-Call-Graph) section for more details.

## Capture from Live Application
The instructions below indicate how to run DyMonD while monitoring an application distributed over several Docker containers. In this type of setup, an additional container is typically used to run a workload for the application to have internal traffic that will be detected by DyMonD. Applications that have been used with DyMonD include the [YCSB](https://github.com/brianfrankcooper/YCSB/wiki) tool, the [TeaStore](https://github.com/DescartesResearch/TeaStore/wiki) microservice, and the [Sock Shop](https://microservices-demo.github.io/docs/index.html) microservice.

The setup for these different third-party applications and workloads is not described in these docs, but the way in which these tools interact with DyMonD is similar and is described below.

1. Open the `DyMonD` repository in two shell windows. The first shell will be used to run the sniffer and the second shell will run the controller. Open as many additional shells as needed to run the third-party application and workload.

2. **If a gateway interface is available and interacts with the application, it must be used as the starting point.** Otherwise, using any shell window which has access to the third-party application, grab the network interface of the service to be used as the starting point for the application being monitored. Assuming the application is set up over multiple Docker containers, run:
    ```
    sudo docker exec -it STARTING_CONTAINER ip a
    ```

    `STARTING_CONTAINER` should be replaced accordingly. A sample output of this command looks like this:

    [[https://github.com/a-a-lohn/DyMonD/blob/main/images/grab_interface.png]]


    The output should be two interfaces: the loopback interface a second interface written in the format of `<STRING>@<LETTERS><NUMBER>`, as seen in the red box. The run the command:

    ```
    ip a|grep ^<NUMBER>
    ```
    
    `<NUMBER>` corresponds to the same number from above. A sample output of this command is:

    [[https://github.com/a-a-lohn/DyMonD/blob/main/images/grab_interface2.png]]

    The portion surrounded by the red box corresponds to the name of the network interface.

3. In the first shell, compile and run the sniffer with:
    
    ```
    ./sniffer.sh [-t SECONDS]
    ```
    
    The `-t` flag is used to indicate how long the sniffer will sniff packets *for each service in the application* (defaults to 30 seconds).

    Note 1: Before running this command, it may be necessary to change permission settings of the sniffer bash script after cloning/pulling the repository with:

    ```
    chmod 750 sniffer.sh
    ```

    Note 2: For subsequent runs, if no changes are made to the source code and no recompilation is needed, the sniffer can be run with:

    ```
    sudo ./sniffer [-t SECONDS]
    ```

4. In the shells meant for the application workload, prepare the workload to be started. Depending on how long the workload may run, it may be preferable to start running immediately before the next step (running the controller). Therefore, it is recommended to read the next step first but to only carry out the commands in that step after starting the workload.

5. In the second shell, if this is the first time the tool is being run and a distributed
setup is being used, first run the following command (it may be necessary to change permission settings prior to running this command):

    ```
    ./protos.sh
    ```

    For all runs, execute the controller script with:

    ```
    python3 script.py -i INTERFACE [-H HOST | -l [LOG]] -d {1,2,3} [-g] [-o OUTPUT]
    ```

    - `-i`: Replace `INTERFACE` with the name of the network interface obtained from step 2.
    
    - `-H`: If the sniffer is running on a different machine than the controller, specify the address of the sniffer host, else omit this argument.
    
    - `-l`: If running in log mode as opposed to TCP mode (read more about this in the [Architecture](Architecture) section), use the `-l` flag and optionally specify the name of the log file (uses `log.txt` if no argument is specified).

    - `-d`: Specify which dictionary text file to use to map network interfaces to their corresponding IP addresses (dictionary may have to be added/modified -- read more about this in the [Issues and Improvements](Known-Issues-and-Future-Improvements) section).

    - `-g`: Indicate if starting interface is a gateway (default is not gateway).
    
    - `-o`: Indicate a specific name of the output file with an argument of the form `*.json` (defaults to `out.json` if option is not used).

    Note: For more details on the available optional arguments for the controller, run:

    ```
    python3 script.py -h
    ```

5. Use the generated output file as input to the visualization tool to see the call graph. See the [Generate Call Graph](Getting-Started#Generate-Call-Graph) section for more details.

# Run DyMonD as Standalone
- can still capture from file / run live
Run the bash script `sniffer.sh` with desired options to compile and run the sniffer. Once compiled, future runs can be made on the executable `sniffer` instead, with the ability to use the same options.

The sniffer program will sniff the given interface/file, produces the `logs/log.txt` and `flows/flows.csv` files and ends.

# Generate Call Graph
Further information about the visualization tool that generates the call graph, including the source code, can be found in the [webvowl1.1.7SE repository](https://github.com/qqqqyyy/webvowl1.1.7SE).