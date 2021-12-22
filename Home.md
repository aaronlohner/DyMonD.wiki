Welcome to the DyMonD wiki. This wiki should be used as a guide to understand and run the DyMonD framework.

DyMonD is designed to easily monitor the health of an application, which may be distributed over several components. In order to accomplish this, the framework has an agent component which detects packets that are transmitted between the various components of the application being monitored. Network packet data is sent from the agent to the controller which collects and analyzes the information. Finally, a call graph is produced to show how all the components in the application are connected.

Check out the other pages in this wiki to learn more the DyMonD framework.

## Table of Contents
### [Getting Started](Getting-Started)
1. [Preliminary Requirements](Getting-Started#Preliminary-Requirements)
2. [Setup Modes](Getting-Started#Setup-Modes)
    1. [Full Framework](Getting-Started#1-Full-Framework-Agent-Controller-Visualization-and-UI)
    2. [Command-line](Getting-Started#2-Command-line-Agent-Controller-and-Visualization)
        1. [Live Application](Getting-Started#2.1-Capture-from-Live-Application)
        2. [File](Getting-Started#2.2-Capture-from-File)
    3. [Standalone](Getting-Started#3-Standalone-Agent)
### [Architecture](Architecture)
1. [Full Framework](Architecture#1-Full-Framework)
2. [Command-line](Architecture#Command-line)
    1. [Live Application](Architecture#2.1-Capture-from-Live-Application)
    2. [File](Architecture#2.2-Capture-from-File)
3. [Standalone](Architecture#Standalone)
### [Developer Notes](Developer-Notes)
1. [Workloads](Developer-Notes#Workloads)
2. [Sending Data](Developer-Notes#Sending-Data)
3. [Miscellaneous](Developer-Notes#Miscellaneous)
### [Issues and Improvements](Known-Issues-and-Future-Improvements)
1. [Known Issues](Known-Issues-and-Future-Improvements#Known-Issues)
2. [Future Improvements](Known-Issues-and-Future-Improvements#Future-Improvements)
3. [Eventual DyMonD Architecture](Known-Issues-and-Future-Improvements#Eventual-DyMonD-Architecture)
