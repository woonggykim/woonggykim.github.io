---
title: "OPC UA integration"
permalink: /topics/opc-ua/
description: "A standalone OPC UA wrapper for legacy OPC Classic servers and an OPC UA framework for IEC 61131-3 PLCs."
lead: "Factories keep machines for decades. I worked on giving old servers and PLCs a modern, vendor-neutral interface without replacing them."
parent: { title: Topics, url: /topics/ }
---
## Background

OPC UA (IEC 62541) is an open standard for exchanging data between PLCs, HMIs and higher-level systems. Its predecessor, OPC Classic, depends on Windows and DCOM, which makes older installations hard to connect.

## Standalone wrapper for legacy servers

I built a wrapper that lets OPC UA clients read data from OPC Classic servers, with no change to the existing system.

- Runs without Windows by using a Java-based DCOM runtime, so it fits on a low-cost embedded board.
- Updates data on events, which shortens the delay compared with periodic sampling.
- Translates the Classic tree into the UA object model.
- Tested with the motion control system of an industrial robot, where it added 18–39% latency.

## OPC UA inside the PLC

I extended the open-source projects Beremiz and OpenOpcUa to support the PLCopen OPC UA specification.

- Server functions publish IEC 61131-3 variables and methods as a standard information model.
- Client function blocks let a PLC read, write and call methods on other servers.
- Real-time control and OPC UA communication run in separate threads, so communication does not disturb the control loop.
- On a 3-axis Cartesian robot, synchronous reads took 9–14 ms, at up to 66 reads per second.

## References

- [Standalone OPC UA Wrapper for Industrial Monitoring and Control Systems](https://doi.org/10.1109/ACCESS.2018.2852792), IEEE Access, 2018
- OPC-UA Communication Framework for PLC-based Industrial IoT Applications, IEEE/ACM IoTDI, 2017 (poster abstract)
