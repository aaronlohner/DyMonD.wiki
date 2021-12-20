The DyMonD framework can be run in three different ways and with a varying number of machines, depending on which of its components are used (see the wiki section on [Architecture](Architecture) for more details). Before usage, each component must first be configured as specified in the following section. 

# Preliminary Requirements

## Agent
- Source: [DyMonD repository](https://github.com/aaronlohner/DyMonD)
- OS: Linux
- C++ dependencies:
    - [`boost`](https://stackoverflow.com/questions/12578499/how-to-install-boost-on-ubuntu) (`boost_filesystem` and `boost_system` needed)
    - [`pcap`](https://askubuntu.com/questions/347788/how-can-i-install-libpcap-header-files-on-ubuntu-12-04) (may already be installed)
    - [`pthread`](https://askubuntu.com/questions/453860/unable-to-locate-package-pthread) (may already be installed)
- Python 3.7 dependencies:
    - `tensorflow` 2.5.0
    - `keras` 2.4.3
    - `numpy` 1.19.5
    - `scikit-learn` 0.20.3
    - `pandas` 0.24.2
- Agent resides on same machine as software switch connecting components of monitored application
- Line 10 of `agent.py` corresponds to absolute path to `Python.h` file (may need to install Python 3.5 for development)
- Lines 4-7 of `Model.py` correspond to absolute paths to Python subfolders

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
- Clone source repository into root of DyMonD repository folder (do not change the directory or filenames)
- Increase font size to 14px on line 8 of `css/webvowl.css`

## UI
- OS: Windows
    - Note: To run on macOS or Linux, `chrome_path` on line 10 of `webserver.py` must be modified accordingly
- `webserver.py` modifications:
    - Value of `host` in `payload` dictionary (line 30) corresponds to address of machine hosting the agent
    - URL in get request `r` (line 34) requires address and port destination of machine hosting the controller

# Setup Modes
The DyMonD framework can be set up in three ways, making use of a different number of the framework's components.

## 1: Full Framework (Agent, Controller, WebVOWL, and UI)
The main way to run DyMonD is by using all three components: the agent, the controller and the visualization tool. The framework can then be used to sniff either a live application or a capture file. Below are step-by-step procedures for running the framework in these two different cases. To use DyMonD in a distributed setup, note the **boldface text** in the steps.

## 2: Command-line (Agent, Controller, and WebVOWL)

### 2.1: Capture from Live Application
The instructions in this section indicate how to run DyMonD while monitoring an application distributed over several Docker containers. In this type of setup, both the agent and controller are run as scripts rather than as servers. (An) additional container(s) is/are typically used to run a workload so that the application has internal traffic to be detected by DyMonD. Applications that have been tested with the DyMonD framework include the [YCSB](https://github.com/brianfrankcooper/YCSB/wiki) tool, the [TeaStore](https://github.com/DescartesResearch/TeaStore/wiki) microservice, and the [Sock Shop](https://microservices-demo.github.io/docs/index.html) microservice. To read more about the setups for these different third-party applications and workloads, visit their respective website and see the [Additional Notes](Additional-Notes) section.

1. Open the `DyMonD` repository in two shell windows. The first shell will be used to run the agent and the second shell will run the controller. **The two shells do not need to be on the same machine**. Also open as many additional shells as needed to run the third-party application and workload on the same machine as the agent.

2. Ensure the `Interfaces.txt` file is up to date with the correct interface-to-IP mapping for each component in the application to be monitored (this is meant to be a temporary requirement—read more about this [here](Known-Issues-and-Future-Improvements#Replace-Interface-Dictionary-with-Flow-Detector-Module)). Also ensure this file is in the correct format, with each line in the form `INTERFACE IP [tag ...]` (only `INTERFACE` and `IP` are mandatory), and with no repeated IP addresses. To do this, conduct the following steps using any shell window which has access to the third-party application:

    1. Run the command:
    ```
    ./get_mapping <CONTAINER_NAME>
    ```
    `CONTAINER_NAME` should be replaced accordingly. The format for the output of this command is `<INTERFACE> <IP>`.

    2. Copy the command output into the `Interfaces.txt` file as a new line, or use it to replace an existing line that has the same IP address.

3. In the first shell, compile the agent by running the command:
    
    ```
    ./agent.sh -c
    ```

4. Run the agent using the command:

    ```
    sudo ./agent -c
    ```

4. In the shells meant for the application workload, prepare the workload to be started. Depending on how long the workload runs for, it may be preferable to start running it immediately before the step 5 (i.e. running the controller). Therefore, it is recommended to prepare the command in step 5 first but to only carry out the command in that step right after starting the workload.

5. In the second shell, **if this is the first time DyMonD is being run and a distributed
setup is being used, first run the following command (it may be necessary to change file permission settings prior to running this command)**:

    ```
    ./protos.sh
    ```

    In all cases, execute the controller script with:

    ```
    python3  controller.py -i IP [-H HOST | -l [LOG]] [-t [5-1000]] [-o OUTPUT]
    ```

    - `-i`: Replace `IP` with the IP address of the first component of the monitored application that will be sniffed.

    - `-H`: **If the agent is running on a different machine than the controller, specify the address of the agent host,** else omit this argument.
    
    - `-l`: If running in log mode as opposed to TCP mode (read more about the difference in this [note](Architecture#A-Note-about-Sending-Flows-TCP-vs-Logging)), use the `-l` flag and optionally specify the name of the log file (uses `log.txt` if no argument is specified).
    
    - `-t`: Specify how long (in seconds) the agent will sniff packets for each service in the application (default is 8 seconds).

    - `-o`: Indicate a specific name of the output file with an argument of the form `*.json` (defaults to `out.json` if option is not used).

    Note: For more details on the available options for the controller, run:

    ```
    python3 controller.py -h
    ```

6. Use the generated output file (located in the `json` folder **on the machine running the controller**) as input to the visualization tool to see the call graph. Further information about the visualization tool that generates the call graph, including its source code and how to run it, can be found in the [webvowl1.1.7SE repository](https://github.com/qqqqyyy/webvowl1.1.7SE).

### 2.2: Capture from File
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

## 3: Standalone (Agent)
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