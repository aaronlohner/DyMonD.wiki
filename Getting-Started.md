***TODO:***
- Include additional requirements for deep learning model

The DyMonD framework can either be run one machine or distributed over two machines, one for sniffing and one for both the controller (i.e. `script.py`) and visualization tool (see the wiki section on [Architecture](Architecture) for more details). For every machine intended to run a component of the framework, clone this repository and ensure that the proper requirements below are respected before running it.

# Requirements
- **OS:** The DyMonD framework is meant to be run on Linux machines.
- **Protobuf:** One of the ways in which flow data is organized by the controller is using [Google Protocol Buffers](https://developers.google.com/protocol-buffers). Protobuf 3.x for Python should be installed from the [release page](https://github.com/protocolbuffers/protobuf/releases).
- **C++:** The sniffer tool is compiled using g++ with the following external libraries:
    - [`pcap`](https://askubuntu.com/questions/347788/how-can-i-install-libpcap-header-files-on-ubuntu-12-04) (likely already installed)
    - [`boost`](https://stackoverflow.com/questions/12578499/how-to-install-boost-on-ubuntu) (`boost_filesystem` and `boost_system` needed)
    - [`pthread`](https://askubuntu.com/questions/453860/unable-to-locate-package-pthread) (likely already installed)
- **Python:** The controller requires Python version 3.5.2 or higher as well as `protobuf` from PyPI

# Run DyMonD with Controller
The main way to run DyMonD is by using all three components. The controller tells the sniffer to run in one of two modes: file mode (i.e. read packets from a capture file) or interface mode (i.e. sniff a live application). The results are reported to the controller where the data is analyzed, and then it is sent to the visualization tool to produce the call graph. Below are the step-by-step procedures for running the framework in its two different modes. **To run the DyMonD in a distributed setup**, note the <mark>highlighted text</mark>.

## Capture from Live Application
The instructions below indicate how to run DyMonD while monitoring an application distributed over several Docker containers. In this type of setup, (an) additional container(s) is/are typically used to run a workload for the application to have internal traffic that will be detected by DyMonD. Applications that have been used with DyMonD include the [YCSB](https://github.com/brianfrankcooper/YCSB/wiki) tool, the [TeaStore](https://github.com/DescartesResearch/TeaStore/wiki) microservice, and the [Sock Shop](https://microservices-demo.github.io/docs/index.html) microservice.

The setup for these different third-party applications and workloads is not described in these docs, but the way in which these tools interact with DyMonD is the same.

1. Open the `DyMonD` repository in two shell windows. The first shell will be used to run the sniffer and the second shell will run the controller. <mark>The two shells need not be on the same machine</mark>. Also open as many additional shells as needed to run the third-party application and workload <mark>on the same machine as the sniffer</mark>.

2. Ensure the `InterfacesX.txt` file (where `X` can be either 1, 2 or 3) is up to date with the correct interface-to-IP mapping for each component in the application to be monitored (this is meant to be a temporary requirement -- read more about this in the [Issues and Improvements](Known-Issues-and-Future-Improvements) section). Also ensure the file is in the correct format, with each line in the form `<interface> <IP> [<tag> ...]` (only the interface and IP are mandatory), with no repeated IP addresses. To do this, conduct the following steps using any shell window which has access to the third-party application.

    1. Display the names of the running Docker containers in the application with:

        ```
        sudo docker ps
        ```
    
    2. For each container that is part of the application:

        1. Run:

            ```
            sudo docker exec -it CONTAINER_NAME ip a
            ```

            `CONTAINER_NAME` should be replaced accordingly. A sample output of this command looks like this:

            [[https://github.com/a-a-lohn/DyMonD/blob/main/images/grab_ip.png]]


            The output should be two interfaces: the loopback interface a second interface written in the format of `<STRING>@<LETTERS><NUMBER>`, as seen in the red box. The value in the green box corresponds to the container's IP address.
        
        2. Run:

            ```
            ip a|grep ^<NUMBER>
            ```
            
            `<NUMBER>` corresponds to the same number from the red box above. A sample output of this command is:

            [[https://github.com/a-a-lohn/DyMonD/blob/main/images/grab_interface2.png]]

            The portion surrounded by the red box corresponds to the name of the network interface for the container.

        3. Ensure the `InterfacesX.txt` file includes a line with the network interface and IP address found above. If an IP address is present on a line with a different interface, replace it with the one found.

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

4. In the shells meant for the application workload, prepare the workload to be started. Depending on how long the workload runs for, it may be preferable to start running immediately before the next step (i.e. running the controller). Therefore, it is recommended to prepare the next step first but to only carry out the commands in that step after starting the workload.

5. In the second shell, <mark>if this is the first time the tool is being run and a distributed
setup is being used, first run the following command (it may be necessary to change permission settings prior to running this command)</mark>:

    ```
    ./protos.sh
    ```

    In all cases, execute the controller script with:

    ```
    python3 script.py -i IP [-H HOST | -l [LOG]] -d {1,2,3} [-o OUTPUT]
    ```

    - `-i`: Replace `IP` with the IP address of the first component of the monitored application that will be sniffed.
    
    - `-H`: <mark>If the sniffer is running on a different machine than the controller, specify the address of the sniffer host,</mark> else omit this argument.
    
    - `-l`: If running in log mode as opposed to TCP mode (read more about this in this [note](Architecture#A-Note-about-Sending-Flows:-TCP-vs-Logging), use the `-l` flag and optionally specify the name of the log file (uses `log.txt` if no argument is specified).

    - `-d`: Specify which dictionary text file to use to map network interfaces to their corresponding IP addresses.
    
    - `-o`: Indicate a specific name of the output file with an argument of the form `*.json` (defaults to `out.json` if option is not used).

    Note: For more details on the available optional arguments for the controller, run:

    ```
    python3 script.py -h
    ```

6. Use the generated output file (located in the `json` folder <mark>on the machine running the controller</mark>) as input to the visualization tool to see the call graph. Further information about the visualization tool that generates the call graph, including its source code and how to run it, can be found in the [webvowl1.1.7SE repository](https://github.com/qqqqyyy/webvowl1.1.7SE).

## Capture from File
1. Open the `DyMonD` repository in two shell windows. <mark>The two shells need not be on the same machine</mark>. The first shell will be used to run the sniffer and the second shell will run the controller.
2. If this is the first time the tool is being run, create a folder called `captures` in the root of the repository <mark>on the machine where the sniffer is to be run</mark>. Ensure that the capture (`*.pcap`) file to be sniffed is located within this folder.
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

4. In the second shell, <mark>if this is the first time the tool is being run and a distributed
setup is being used, first run the following command (it may be necessary to change permission settings prior to running this command)</mark>:

    ```
    ./protos.sh
    ```

    In all cases, execute the controller script with:

    ```
    python3 script.py -f FILE [-H HOST | -l [LOG]] [-o OUTPUT]
    ```

    - `-f`: Replace `FILE` with the name of the capture file, including the file extension.
    
    - `-H`: <mark>If the sniffer is running on a different machine than the controller, specify the address of the sniffer host,</mark> else omit this argument.
    
    - `-l`: If running in log mode as opposed to TCP mode (read more about this in the [Architecture](Architecture) section), use the `-l` flag and optionally specify the name of the log file (uses `log.txt` if no argument is specified).
    
    - `-o`: Indicate a specific name of the output file with an argument of the form `*.json` (defaults to `out.json` if option is not used).

    Note: For more details on the available optional arguments for the controller, run:

    ```
    python3 script.py -h
    ```

5. Use the generated output file (located in the `json` folder <mark>on the machine running the controller</mark>) as input to the visualization tool to see the call graph. Further information about the visualization tool that generates the call graph, including its source code and how to run it, can be found in the [webvowl1.1.7SE repository](https://github.com/qqqqyyy/webvowl1.1.7SE)

# Run DyMonD as Standalone
Standalone mode runs the sniffer on its own, without the controller. This mode does not allow for a distributed setup nor does it produce a JSON file that can be used for the visualization tool to generate a call graph. It is still possible to capture from either a file or a live application. However, without the controller, for live application captures the sniffer will only monitor network traffic on the inputted starting interface.

To run DyMonD in standalone mode, compile and run the sniffer with:

```
./sniffer.sh (-f FILE | -i INTERFACE)
```

If capturing from file, replace `FILE` with the name of the capture file, including the file extension.

If capturing from live application, replace `INTERFACE` with the name of the starting interface. To determine how to obtain the name of the starting interface, see step 2.2.1-2 of the [Capture from Live Application](Getting-Started#Capture-from-Live-Application) section.

Note 1: Before running this command, it may be necessary to change permission settings of the sniffer bash script after cloning/pulling the repository with:

```
chmod 750 sniffer.sh
```

Note 2: For subsequent runs, if no changes are made to the source code and no recompilation is needed, the sniffer can be run with:

```
sudo ./sniffer (-f FILE | -i INTERFACE)
```

The sniffer will sniff the given interface/file for 30 seconds and produce a file called `logs/log.txt`.