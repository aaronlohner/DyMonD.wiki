The DyMonD framework can be run in three different ways, depending on which of its components are used (see the wiki section on [Architecture](Architecture) for more details). Before usage, each component must first be configured on as specified in the following section. 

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
    - `waitress`

## UI and Visualization
- Source: [DyMonD-local repository](https://github.com/aaronlohner/DyMonD-local)
- Clone source repository onto local machine
- `ui_server.py` modifications (only needed if running setup 1 below):
    - Default OS is Windows. To run on macOS or Linux, `chrome_path` on line 9 of `ui_server.py` must be modified accordingly
    - Value of `host` in `payload` dictionary (line 28) corresponds to address of machine hosting the agent
    - URL in GET request `r` (line 32) requires address and port destination of machine hosting the controller
- Python dependencies (for UI only):
    - `flask`
    - `waitress`

# Setup Modes
The DyMonD framework can be set up in three ways, each making use of a different set of the framework's components. For the setups that monitor a live application, the monitored application is assumed to be distributed over several Docker containers. (An) additional container(s) is/are typically used to run a workload so that the application has internal traffic to be detected by DyMonD. Applications that have been tested with the DyMonD framework include the [YCSB](https://github.com/brianfrankcooper/YCSB/wiki) tool, the [TeaStore](https://github.com/DescartesResearch/TeaStore/wiki) microservice, and the [Sock Shop](https://microservices-demo.github.io/docs/index.html) microservice. To read more about the setups for these different third-party applications and workloads, visit their respective website and see the [Additional Notes](Additional-Notes) section.

In all cases, to use DyMonD in a distributed setup, make note of the **boldface text** in the steps.

## 1: Full Framework (Agent, Controller, WebVOWL, and UI)
The main way to run DyMonD is to monitor a live application by using all four of the framework's components.

1. On the machine hosting the controller, start up the controller by running the following command from the root of the `DyMonD` repository:
    ```
    waitress-serve --port=8000 controller:app
    ```

    Note: The default port to host the controller is 8000. Changing this would affect the port that must be specified in the GET request `r` of `ui_server.py` (from `DyMonD-local`) on line 32.

2. On the machine hosting the agent, compile the agent by running the following command from the root of the `DyMonD` repository:
    ```
    ./agent.sh
    ```

    Subsequently run the agent using the command:

    ```
    sudo ./agent
    ```

3. On the local machine, start up the UI by running the following command from the root of the `DyMonD-local` repository:
    ```
    waitress-serve --listen=localhost:5000 ui_server:app
    ```

4. If using a workload to generate traffic for the monitored application, start up the workload now.

5. Enter the required information in the UI to start the monitoring process.

6. Once the monitoring is complete, in the menu on the bottom of the newly opened tab, click `Ontology` > `Select ontology file` and open the newly generated JSON file (with the name as specified in step 5) under `DyMonD-local/json`.

## 2: Command-line (Agent, Controller, and WebVOWL)
The command-line setup of the framework can be used to sniff either a live application or a capture file.

### 2.1: Capture from Live Application
The instructions in this section indicate how to run DyMonD while monitoring an application distributed over several Docker containers. In this type of setup, both the agent and controller are run as scripts rather than as servers.

1. Open the `DyMonD` repository in two shell windows. The first shell will be used to run the agent and the second shell will run the controller. **The two shells do not need to be on the same machine.** Also open as many additional shells as needed to run the third-party application and workload on the same machine as the agent.

2. Ensure the `Interfaces.txt` file is up to date with the correct interface-to-IP mapping for each component in the application to be monitored (this is meant to be a temporary requirement—read more about this [here](Known-Issues-and-Future-Improvements#Replace-Interface-Dictionary-with-Flow-Detector-Module)). Also ensure this file is in the correct format, with each line in the form `INTERFACE IP [tag ...]` (only `INTERFACE` and `IP` are mandatory), and with no repeated IP addresses. To do this, conduct the following steps using any shell window which has access to the third-party application:

    1. Run the command:
    ```
    ./get_mapping CONTAINER_NAME
    ```
    `CONTAINER_NAME` should be replaced accordingly. The format for the output of this command is `INTERFACE IP`.

    2. Copy the command output into the `Interfaces.txt` file as a new line, or use it to replace an existing line that has the same IP address.

3. In the first shell, compile the agent by running the command:
    
    ```
    ./agent.sh
    ```

    Subsequently run the agent using the command:

    ```
    sudo ./agent -c
    ```

4. If using a workload to generate traffic for the monitored application: In the shells meant for the application workload, prepare the workload to be started. Depending on how long the workload runs for, it may be preferable to start running it immediately before the step 5 (i.e. running the controller). Therefore, it is recommended to prepare the command in step 5 first but to only carry out the command in that step right *after* starting the workload.

5. In the second shell, **if this is the first time DyMonD is being run and a distributed setup is being used, first run the following command**:

    ```
    ./protos.sh
    ```

    In all cases, execute the controller script with:

    ```
    python3 controller.py -i IP [-H [HOST] | -l [LOG]] [-t [5-1000]] [-o OUTPUT]
    ```

    - `-i`: Replace `IP` with the IP address of the first component of the monitored application that will be sniffed.

    - `-H`: **If the agent is running on a different machine than the controller, specify the address of the agent host,** else omit this argument (defaults to localhost).
    
    - `-l`: If running in log mode as opposed to TCP mode (read more about the difference in this [note](Architecture#A-Note-about-Sending-Flows-TCP-vs-Logging)), use the `-l` flag and optionally specify the name of the log file (uses `log.txt` if no argument is specified).
    
    - `-t`: Specify how long (in seconds) the agent will sniff packets for each service in the application (default is 8 seconds).

    - `-o`: Indicate a specific name of the output file with an argument of the form `*.json` (defaults to `out.json` if option is not used).

    Note: For more details on the available options for the controller, run:

    ```
    python3 controller.py -h
    ```

6. Use the generated output file (located in the `json` folder **on the machine running the controller**) as input to the visualization tool to see the call graph. Further information about the visualization tool that generates the call graph, including its source code and how to run it, can be found in the [webvowl1.1.7SE repository](https://github.com/qqqqyyy/webvowl1.1.7SE).

### 2.2: Capture from File
In this setup, the framework reads packet information from a pcap file rather than monitor a live application.

1. Open the `DyMonD` repository in two shell windows. **The two shells do not need to be on the same machine.** The first shell will be used to run the agent and the second shell will run the controller.

2. If this is the first time DyMonD is being run, create a folder called `captures` in the root of the repository **on the machine where the agent is to be run.** Ensure that the capture file (should be a `.pcap` file) to be sniffed is located within this folder.

3. In the first shell, compile the agent by running the command:
    
    ```
    ./agent.sh
    ```

    Subsequently run the agent using the command:

    ```
    sudo ./agent -c
    ```

4. In the second shell, **if this is the first time DyMonD is being run and a distributed setup is being used, first run the following command**:

    ```
    ./protos.sh
    ```

    In all cases, execute the controller script with:

    ```
    python3 controller.py -f FILE [-H [HOST] | -l [LOG]] [-t [5-1000]] [-o OUTPUT]
    ```

    - `-f`: Replace `FILE` with the name of the capture file, including the file extension.
    
    - `-H`: **If the agent is running on a different machine than the controller, specify the address of the agent host,** else omit this argument (defaults to localhost).
    
    - `-l`: If running in log mode as opposed to TCP mode (read more about the difference in this [note](Architecture#A-Note-about-Sending-Flows-TCP-vs-Logging)), use the `-l` flag and optionally specify the name of the log file (uses `log.txt` if no argument is specified).

    - `-t`: Specify how long (in seconds) the agent will sniff packets for each service in the application (default is 8 seconds).
    
    - `-o`: Indicate a specific name of the output file with an argument of the form `*.json` (defaults to `out.json` if option is not used).

    Note: For more details on the available optional arguments for the controller, run:

    ```
    python3 controller.py -h
    ```

5. Use the generated output file (located in the `json` folder **on the machine running the controller**) as input to the visualization tool to see the call graph. Further information about the visualization tool that generates the call graph, including its source code and how to run it, can be found in the [webvowl1.1.7SE repository](https://github.com/qqqqyyy/webvowl1.1.7SE)

## 3: Standalone (Agent)
The standalone setup runs the agent on its own. It does not produce a JSON file that can be used for the visualization tool to generate a call graph. In standalone, it is still possible to capture from either a live application or a file. However, without the controller, the agent will only monitor network traffic on a single component during live application capture.

To run DyMonD in the standalone setup, compile the agent with:

```
./agent.sh
```

For subsequent runs of the agent, if no changes are made to the source code and no recompilation is needed, the agent can be run using the command:

```
sudo ./agent (-f FILE | -i IP)
```

If capturing from a file, replace `FILE` with the name of the capture file, including the file extension.

If capturing from a live application, replace `IP` with the name of the IP address of the only component of the monitored application that will be sniffed.

The agent will sniff the given interface/file for 30 seconds and produce a file called `log.txt` in the `logs` folder.