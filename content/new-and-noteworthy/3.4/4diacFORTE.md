---
title: 4diac FORTE
description: "Reworked network communication infrastructure, enhanced OPC UA and EtherCAT support, and modernization of industrial I/O support."
---

4diac FORTE 3.4 brings substantial improvements to network communication, OPC UA connectivity, and industrial I/O support.
Furthermore, this release continues the modernization of the runtime and improves the robustness of IEC 61499 application execution.

### Communication Infrastructure

The network communication infrastructure has undergone a substantial rework to improve robustness under adverse network conditions.

* New `tcp_parallel` communication channel supporting non-blocking, parallel connection attempts
* More detailed reporting of network-related errors
* Improved TCP and UDP connection handling, reconnection, and resource management
* Comprehensive new unit and system tests for network communication

### OPC UA

[OPC UA support](/4diac/doc/communication/opcua.html) has been extended and made more robust:

* New helper functions for constructing OPC UA identifiers and paths
* Automatic reconnection and subscription recovery when an OPC UA
  server becomes unresponsive
* Improved client connection handling and server resource management
* More informative diagnostics, including full function block paths
* Updated [open62541 to version 1.5.8](https://github.com/open62541/open62541/releases/tag/v1.5.8)

### Industrial I/O Support

The legacy parameter-based I/O interface has been removed in favor of the [resource-based I/O configuration and assignment mechanism](/4diac/doc/io_config/overview.html).

As part of this modernization, the following obsolete I/O modules have been removed: `CONMELEON_C1`, `I2C_Dev`, `LMS_EV3`, `MLPI`, `Odroid`, `PiFace`, `Raspberry_SPS`, and `uMIC`.

Furthermore, several improvements to the current I/O infrastructure provide more robust initialization, reconfiguration, and shutdown. 
[GPIOChip](/4diac/doc/io_config/gpiochip.html) now uses `STRING` for I/O assignment identifiers, also resolving issues with identifiers longer than 15 characters.

### EtherCAT

Building on the EtherCAT support introduced in Eclipse 4diac 3.3, several aspects have been improved:

* Configuration and initialization of multiple EtherCAT devices
* Thread-safe access to the EtherCAT process image
* Initialization and validation of bus cycle intervals
* I/O handle management and lifecycle handling
* Deployment of EtherCAT device and module configurations

### IEC 61499 Runtime

* Support for negated connections to members of structured data types
* Improved handling of generic `VAR_IN_OUT` connections
* Improved initialization of generic derived data types
* More robust resource shutdown and deletion

### Function Block and Function Library

* `E_TRIG` now triggers events sequentially, avoiding event queue overload and ensuring that `CNF` is issued only after all triggered events have been executed.
* New generic implementation of `E_D_FF_ANY_1` to `E_D_FF_ANY_5` supporting data change detection across multiple, differently typed data channels.
* Regenerated bit string assembling and splitting, scaling, fieldbus conversion, and timing functions using the latest C++ code exporter.

### Tracing and Replay Debugging

The tracing infrastructure used for [Replay Debugging](/4diac/doc/tutorials/replaydebugger.html) has been streamlined by moving trace management to the event chain execution thread and eliminating redundant trace events.
This substantially reduces the amount of generated trace data.

### Build and Integration

Improved CMake package integration, dependency resolution, and installation of I/O infrastructure headers.

For further details on the individual changes, see the [4diac FORTE 3.4 milestone](https://github.com/eclipse-4diac/4diac-forte/milestone/5).

