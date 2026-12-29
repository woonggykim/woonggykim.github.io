---
title: "Automotive embedded security"
permalink: /topics/automotive-embedded-security/
description: "MACsec/MKA for in-vehicle Ethernet, platform security, UN R155 tooling and UWB passenger detection."
lead: "A vehicle is a network of controllers. I develop the software that lets them trust each other and protect what they exchange."
parent: { title: Topics, url: /topics/ }
---
## In-vehicle Ethernet

MACsec (IEEE 802.1AE) protects each Ethernet frame on a link. MKA (IEEE 802.1X) authenticates the peers and distributes the keys. I develop MACsec/MKA software in C, first for application processors and now as AUTOSAR basic software for microcontrollers. The microcontroller stack is compatible with OPEN Alliance TC17, and I run interoperability tests on it.

## Platform security

I have worked on Secure Boot, security functions based on a trusted execution environment, the JNI layers that connect them to Android, and PKCS#11 secure storage on QNX.

## Cybersecurity process

UN ECE R155 requires manufacturers to manage vehicle cybersecurity risk. I developed the backend and REST APIs of a system for threat analysis and risk assessment, cybersecurity plans and reports.

## Passenger detection with UWB

Digital keys already put ultra-wideband (UWB) radios in the car. I led a proof of concept that reuses them to detect passengers, without a dedicated sensor. A neural network classifies small changes in the channel impulse response. Detection accuracy was over 90% in vehicle tests.

## References

- [KR 10-2635461](https://patents.google.com/patent/KR102635461B1/en), Method and Apparatus for Detecting Passengers within a Vehicle
