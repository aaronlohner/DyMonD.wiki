- prep captures/workloads

The DyMonD framework can either be run one machine or distributed over two machines, one for sniffing and one for the controller and visualization tool (see the wiki section on [Architecture](Architecture) for more details). For each machine intended to run a component of the framework, clone this repository and ensure that the proper requirements below are respected before running it.

# Requirements
- OS: The DyMonD framework is meant to be run on Linux machines.
- Protobuf: One of the methods of communication used between the sniffing tool and the controller is by using [Google Protocol Buffers](https://developers.google.com/protocol-buffers). On all machines running DyMonD, Protobuf 3.x for C++ and Python should be installed from the [release page](https://github.com/protocolbuffers/protobuf/releases) (note that the `protobuf-all-3.*` release can be installed instead of the individual `protobuf-cpp-3.*` and `protobuf-python-3.*` releases).
- C++: The sniffer tool is compiled using g++ with the following external libraries:
    - [`pcap`](https://askubuntu.com/questions/347788/how-can-i-install-libpcap-header-files-on-ubuntu-12-04) (likely already installed)
    - [`boost`](https://stackoverflow.com/questions/12578499/how-to-install-boost-on-ubuntu) (`boost_filesystem` and `boost_system` needed)
    - [`pthread`](https://askubuntu.com/questions/453860/unable-to-locate-package-pthread) (likely already installed)
    - [`protobuf`](https://github.com/protocolbuffers/protobuf/tree/master/src)
- Python: The controller requires Python version 3.5.2 or higher as well as `protobuf` from PyPI

# Run DyMonD with Controller
The primary way to run DyMonD is by using all three components. The controller tells the sniffer to run in one of two modes: file mode (i.e. read packets from a capture file) or interface mode (i.e. sniff a live application using network interfaces). The results are reported to the controller where the data is analyzed, and then it is sent to the visualization tool to produce the call graph. Below are the step-by-step procedures for running the sniffer in the two different modes.

## Capture from File
1. Open the `DyMonD` repository in two shell windows.
2. If this is the first time the tool is being run, create a folder called `captures` in the root of the repository on the machine where the sniffer is to be run. Ensure that the capture (`*.pcap`) file to be sniffed is located within this folder.
3. In the first shell, compile and run the sniffer with:
    
    ```
    ./sniffer.sh [-t SECONDS]
    ```
    
    The `-t` flag is used to indicate how long the sniffer will sniff (defaults to 30 seconds).

    Note: For subsequent runs, if no changes are made to the source code and no recompilation is needed, the sniffer can be run with:

    ```
    ./sniffer [-t SECONDS]
    ```

4. In the second shell, run the controller script with:

    ```
    python3 script.py -f FILE [-H HOST] [-l [LOG]] [-o OUTPUT]
    ```

    Replace `FILE` with the name of the capture file, including the file extension.
    
    If the sniffer is running on a different machine than the controller, specify the address of the sniffer host, else omit this argument.
    
    If running in log mode as opposed to TCP mode (read more about this in the [Architecture](Architecture) section), use the `-l` flag and optionally specify the name of the log file (uses `log.txt` if no argument is specified).
    
    To indicate a specific name of the output file, use the `-o` option with an argument of the form `*.json` (defaults to `out.json` if option is not used).

    Note: For more details on the available optional arguments for the controller, run:

    ```
    python3 script.py -h
    ```

5. Use the generated output file as input to the visualization tool to see the call graph. See the [Generate Call Graph](Getting-Started#Generate-Call-Graph) section for more details.

## Capture from Live Application
The instructions below indicate how to run the application while monitoring the connections for a running YCSB client container. Running the application for a different container would be similar.

1. Open three shell windows on the `compute-04` node.

In the first shell:

2. Grab the network interface of the YCSB webserver to sniff. To do so, run `sudo docker exec -it webserver ip a`
The output should be two interfaces: the loopback interface a second interface written in the format of `<number>: <interface name>@<letters><number>`.
3. Exit the docker container (should be done automatically) and run `ip a|grep ^<number>` using the final `<number>` portion from the output above. The output shows the localhost's interface name connected to the YCSB webserver container in the same format as above.
4. In the `DyMonD` repository, run the bash script `sniffer.sh` *without* any options to compile and run the sniffer.

In the second shell:

5. Enter the following command to open the YCSB container: `sudo docker exec -it ycsbclient bash`
6. Run `cd YCSBCLIENT/bin`, then run the YCSB workload by using the following command (note that once this command is entered, the workload will run for 60 seconds, so the next step (step 7) should be executed immediately after this step):

`./ycsb run jdbc  -P ../workloads/workloadc  -p jdbc.driver=com.mysql.jdbc.Driver  -p db.url=jdbc:mysql://172.16.1.8:3306/YCSB  -p db.user=root  -p db.passwd=root  -s  -threads 20  -target 0  -p measurementtype=timeseries  -p timeseries.granularity=20000`

7. In the third shell, in the `DyMonD` repository, run the client with the interface option by running `python3 script.py -i [INTERFACE]` (run `python3 script.py -h` for help with this script's options).

The sniffer program will sniff the given interface and sends the results to the client, which subsequently produces the call graph for the application being monitored in the `json` directory.

# Run DyMonD as Standalone
- can still capture from file / run live
Run the bash script `sniffer.sh` with desired options to compile and run the sniffer. Once compiled, future runs can be made on the executable `sniffer` instead, with the ability to use the same options.

The sniffer program will sniff the given interface/file, produces the `logs/log.txt` and `flows/flows.csv` files and ends.

# Generate Call Graph
Further information about the visualization tool that generates the call graph, including the source code, can be found in the [webvowl1.1.7SE repository](https://github.com/qqqqyyy/webvowl1.1.7SE).