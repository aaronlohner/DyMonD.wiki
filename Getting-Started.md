***TODO:***
- Include additional requirements for deep learning model


The DyMonD framework can either be run on one machine or distributed over two machines: one for the agent and another for the controller (see the wiki section on [Architecture](Architecture) for more details). In addition, the user's local machine is used to host the WebVOWL visualization tool.

# Requirements

## Agent
- Source: [DyMonD repository](https://github.com/aaronlohner/DyMonD)
- OS: Linux
- C++ dependencies:
    - [`pcap`](https://askubuntu.com/questions/347788/how-can-i-install-libpcap-header-files-on-ubuntu-12-04) (likely already installed)
    - [`boost`](https://stackoverflow.com/questions/12578499/how-to-install-boost-on-ubuntu) (`boost_filesystem` and `boost_system` needed)
    - [`pthread`](https://askubuntu.com/questions/453860/unable-to-locate-package-pthread) (may already be installed)
- Python 3.7 dependencies:
    - `tensorflow` 2.5.0
    - `keras` 2.4.3
    - `numpy` 1.19.5
    - `scikit-learn` 0.20.3
    - `pandas` 0.24.2
- Miscellaneous:
    - Agent must reside on same machine as software switch connecting components of monitored application
    - Python path on lines 4-7 of `Model.py` must be changed accordingly

## Controller
- Source: [DyMonD repository](https://github.com/aaronlohner/DyMonD)
- OS: Linux
- Protobuf 3.x for Python should be installed from the [Protobuf release page](https://github.com/protocolbuffers/protobuf/releases)
- Python 3.5 dependencies:
    - `protobuf`
    - `google-api-python-client`
    - `flask`

## WebVOWL
- Source: [WebVOWL1.1.7SE repository](https://github.com/qqqqyyy/webvowl1.1.7SE)
- OS: Windows
    - Note: To run on macOS or Linux, `chrome_path` on line 10 of `webserver.py` must be modified accordingly
- Miscellaneous: Increase font size to 14px on line 8 of `css/webvowl.css`

# Run Full DyMonD Framework
The main way to run DyMonD is by using all three of its components: the agent, the controller and the visualization tool. The framework can then be used to sniff either a live application or a capture file. Below are step-by-step procedures for running the framework in these two different cases. To use DyMonD in a distributed setup, note the **boldface text** in the steps.

## Capture from Live Application
The instructions in this section indicate how to run DyMonD while monitoring an application distributed over several Docker containers. In this type of setup, (an) additional container(s) is/are typically used to run a workload so that the application has internal traffic to be detected by DyMonD. Applications that have been tested with the DyMonD framework include the [YCSB](https://github.com/brianfrankcooper/YCSB/wiki) tool, the [TeaStore](https://github.com/DescartesResearch/TeaStore/wiki) microservice, and the [Sock Shop](https://microservices-demo.github.io/docs/index.html) microservice. To read more about the setups for these different third-party applications and workloads, visit their respective website and see the [Additional Notes](Additional-Notes) section.

1. Open the `DyMonD` repository in two shell windows. The first shell will be used to run the agent and the second shell will run the controller. **The two shells do not need to be on the same machine**. Also open as many additional shells as needed to run the third-party application and workload on the same machine as the agent.

2. Ensure the `InterfacesX.txt` file (where `X` can be either 1, 2 or 3) is up to date with the correct interface-to-IP mapping for each component in the application to be monitored (this is meant to be a temporary requirement—read more about this [here](Known-Issues-and-Future-Improvements#Replace-Interface-Dictionary-with-Flow-Detector-Module)). Also ensure this file is in the correct format, with each line in the form `INTERFACE IP [tag ...]` (only `INTERFACE` and `IP` are mandatory), and with no repeated IP addresses. To do this, conduct the following steps using any shell window which has access to the third-party application:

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

3. In the first shell, compile and run the agent by running the command:
    
    ```
    ./agent.sh [-t SECONDS]
    ```
    
    The `-t` flag is used to indicate how long the agent will sniff packets *for each service in the application* (default is 30 seconds).

    Note 1: Before running the above command, it may be necessary to change permission settings of the agent bash script with:

    ```
    chmod 750 agent.sh
    ```

    Note 2: For subsequent runs of the agent, if no changes are made to the source code and no recompilation is needed, the agent can be run using the command:

    ```
    sudo ./agent [-t SECONDS]
    ```

4. In the shells meant for the application workload, prepare the workload to be started. Depending on how long the workload runs for, it may be preferable to start running it immediately before the step 5 (i.e. running the controller). Therefore, it is recommended to prepare the command in step 5 first but to only carry out the command in that step right after starting the workload.

5. In the second shell, **if this is the first time DyMonD is being run and a distributed
setup is being used, first run the following command (it may be necessary to change file permission settings prior to running this command)**:

    ```
    ./protos.sh
    ```

    In all cases, execute the controller script with:

    ```
    python3 controller.py -i IP -d {1,2,3} [-H HOST | -l [LOG]] [-o OUTPUT]
    ```

    - `-i`: Replace `IP` with the IP address of the first component of the monitored application that will be sniffed.

    - `-d`: Specify which dictionary text file to use to map network interfaces to their corresponding IP addresses.
    
    - `-H`: **If the agent is running on a different machine than the controller, specify the address of the agent host,** else omit this argument.
    
    - `-l`: If running in log mode as opposed to TCP mode (read more about the difference in this [note](Architecture#A-Note-about-Sending-Flows-TCP-vs-Logging)), use the `-l` flag and optionally specify the name of the log file (uses `log.txt` if no argument is specified).
    
    - `-o`: Indicate a specific name of the output file with an argument of the form `*.json` (defaults to `out.json` if option is not used).

    Note: For more details on the available options for the controller, run:

    ```
    python3 controller.py -h
    ```

6. Use the generated output file (located in the `json` folder **on the machine running the controller**) as input to the visualization tool to see the call graph. Further information about the visualization tool that generates the call graph, including its source code and how to run it, can be found in the [webvowl1.1.7SE repository](https://github.com/qqqqyyy/webvowl1.1.7SE).

## Capture from File
1. Open the `DyMonD` repository in two shell windows. **The two shells do not need to be on the same machine**. The first shell will be used to run the agent and the second shell will run the controller.
2. If this is the first time DyMonD is being run, create a folder called `captures` in the root of the repository **on the machine where the agent is to be run**. Ensure that the capture file (should be a `.pcap` file) to be sniffed is located within this folder.
3. In the first shell, compile and run the agent by running the command:
    
    ```
    ./agent.sh [-t SECONDS]
    ```
    
    The `-t` flag is used to indicate how long the agent will sniff (default is 30 seconds).

    Note 1: Before running this command, it may be necessary to change permission settings of the agent bash script with:

    ```
    chmod 750 agent.sh
    ```

    Note 2: For subsequent runs of the agent, if no changes are made to the source code and no recompilation is needed, the agent can be run using the command:

    ```
    sudo ./agent [-t SECONDS]
    ```

4. In the second shell, **if this is the first time DyMonD is being run and a distributed
setup is being used, first run the following command (it may be necessary to change file permission settings prior to running this command)**:

    ```
    ./protos.sh
    ```

    In all cases, execute the controller script with:

    ```
    python3 controller.py -f FILE [-H HOST | -l [LOG]] [-o OUTPUT]
    ```

    - `-f`: Replace `FILE` with the name of the capture file, including the file extension.
    
    - `-H`: **If the agent is running on a different machine than the controller, specify the address of the agent host,** else omit this argument.
    
    - `-l`: If running in log mode as opposed to TCP mode (read more about the difference in this [note](Architecture#A-Note-about-Sending-Flows-TCP-vs-Logging)), use the `-l` flag and optionally specify the name of the log file (uses `log.txt` if no argument is specified).
    
    - `-o`: Indicate a specific name of the output file with an argument of the form `*.json` (defaults to `out.json` if option is not used).

    Note: For more details on the available optional arguments for the controller, run:

    ```
    python3 controller.py -h
    ```

5. Use the generated output file (located in the `json` folder **on the machine running the controller**) as input to the visualization tool to see the call graph. Further information about the visualization tool that generates the call graph, including its source code and how to run it, can be found in the [webvowl1.1.7SE repository](https://github.com/qqqqyyy/webvowl1.1.7SE)

# Run DyMonD Agent as Standalone
The standalone setup runs the agent on its own, without the controller. It does not produce a JSON file that can be used for the visualization tool to generate a call graph. In standalone, it is still possible to capture from either a live application or a file. However, without the controller, the agent will only monitor network traffic on a single component during live application capture.

To run DyMonD in the standalone setup, compile and run the agent with:

```
./agent.sh (-f FILE | -i INTERFACE)
```

If capturing from a file, replace `FILE` with the name of the capture file, including the file extension.

If capturing from a live application, replace `INTERFACE` with the name of the interface of the component to be monitored. To determine how to obtain the name of an interface for a Docker container, see steps 2.ii.a-b of the [Capture from Live Application](Getting-Started#Capture-from-Live-Application) section.

Note 1: Before running the above command, it may be necessary to change permission settings of the agent bash script with:

```
chmod 750 agent.sh
```

Note 2: For subsequent runs of the agent, if no changes are made to the source code and no recompilation is needed, the agent can be run using the command:

```
sudo ./agent (-f FILE | -i INTERFACE)
```

The agent will sniff the given interface/file for 30 seconds and produce a file called `log.txt` in the `logs` folder.