---
title: "EtherCAT clock synchronization"
permalink: /topics/ethercat/
description: "Measuring and improving distributed clock synchronization in EtherCAT motion control networks."
lead: "Every device on a control network has its own clock. I studied how closely EtherCAT can align them, and what limits it."
parent: { title: Topics, url: /topics/ }
---
## Background

EtherCAT is an industrial Ethernet standard for motion control and automation. One frame passes through every device, and each device reads and writes its data as the frame goes by. Its distributed clock mechanism aligns the devices so that several drives or sensors can act together.

## What I did

- Built a complete control platform with Xenomai and the IgH EtherCAT master, so that timing could be measured at source level.
- Tested synchronization while varying the number of slave devices, the drift-compensation interval and the time base.
- Showed that choosing the master clock or a slave clock as the time base changes the master's behavior, and with it the stability and accuracy of synchronization.
- Derived configuration guidelines for industrial networks from those results.

## The patent

The patented method sets up distributed clocks automatically:

1. Measure relay, processing and return delays of every slave in a trial run.
2. Calculate the smallest safe delay between the start of the control cycle and synchronized actuation.
3. Set the master's distributed clock parameters from that result, without manual tuning.

## References

- [Evaluation of EtherCAT Clock Synchronization in Distributed Control Systems](https://doi.org/10.3795/KSME-A.2014.38.7.785), Trans. Korean Soc. Mech. Eng. A, 2014
- Scalable Motion Control System Using EtherCAT-based Shared Variables, IEEE ETFA, 2015
- [KR 10-1492910](https://patents.google.com/patent/KR101492910B1/en), Method and System for Distributed Clock Synchronization Based on EtherCAT
