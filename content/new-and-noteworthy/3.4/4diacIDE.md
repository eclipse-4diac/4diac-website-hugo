---
title: 4diac IDE
description: > 
  New snapshot debugging capabilities, enhanced graphical queries in the Bulk Editor, EtherCAT engineering support, improved library management, and more efficient graphical and documentation editing workflows."
---

4diac IDE 3.4 introduces new capabilities for debugging running control applications, querying large function block networks, and engineering EtherCAT devices. Furthermore, this release brings substantial improvements to library management, graphical editors, integrated documentation, and the underlying technology stack.

### Snapshot and Replay Debugging

With the introduction of Snapshot Debugging, function block instances can now be debugged using values and states retrieved directly from a running control application.

* Dedicated launch configuration for snapshot-based debugging
* Start Snapshot Debugging directly from the context menu of function block instances
* Improved navigation, keyboard shortcuts, and visual feedback in [Replay Debugging](/4diac/doc/tutorials/replaydebugger.html)
* Enhanced event selection and state comparison
* Improved management and presentation of comments in execution traces

### Bulk Editor and Graphical Queries

The graphical query capabilities introduced in previous releases have been substantially extended, making the Bulk Editor more powerful when working with large-scale control applications.

* Extended query capabilities for function blocks, types, connections, attributes, and subapplication hierarchies
* Support for combining and negating query constraints using AND, OR, and NOT
* Redesigned graphical query editor with improved editing, navigation, layout, and zoom capabilities
* Queries can now be saved as `.query` files and reopened directly from the System Explorer
* Improved navigation between query results and their corresponding model elements

### EtherCAT Engineering

Building on the EtherCAT runtime support introduced in 4diac FORTE 3.3, this release brings dedicated EtherCAT engineering support to 4diac IDE.

* New EtherCAT Slave Information (ESI) import wizard for generating EtherCAT device and module function block types
* EtherCAT controller, adapter, and configuration data types included in the standard I/O library
* Automatic integration of required I/O library dependencies when importing ESI files

### Function Block Network Editing

Several improvements simplify everyday engineering tasks in function block networks.

* Reorganized context menus and extended double-click menu with direct creation of subapplications and comments
* Add members to structured data types directly by dragging connections to structured data pins
* Improved creation of structured data member connections across subapplication boundaries
* Easier management of member access pin visibility
* Support for instance-specific attributes on typed subapplications
* Improved breadcrumb navigation and editor lifecycle handling, particularly when working with nested subapplications

### ECC Editor

The ECC editor has received several improvements to make creating and maintaining execution control charts more intuitive.

* Create new ECC states by double-clicking on the canvas
  and entering their names
* Automatic transition routing that avoids overlapping
  unrelated ECC states
* Preservation of transition layouts when moving ECC states
* Improved transition reconnection handling

### Integrated AsciiDoc Documentation

The integrated AsciiDoc documentation editor has been substantially extended to simplify the creation and maintenance of documentation for IEC 61499 types.

* Side-by-side editing and live preview with improved
  preview performance
* Formatting toolbar and keyboard shortcuts for common
  AsciiDoc elements
* Image insertion and drag-and-drop support with automatic
  asset management
* Extended AsciiDoc macros for referencing IEC 61499 elements,
  including nested types and their members
* Code completion for type reference macros
* Documentation assets are included in library exports

### Library Management

Further improvements to library management simplify the creation, distribution, and reuse of IEC 61499 libraries.

* New library export wizard with a preview of the selected library contents
* Extended validation of library manifests, version information, dependencies, and include/exclude patterns
* Improved online library catalogue with support for libraries from multiple configured sources
* More robust library downloads, dependency resolution, caching, and error handling
* Unified and extensible infrastructure for library package downloaders

### Structured Text and Validation

* Improved parsing of time literals, strings, wide strings, and nested array initializers
* Improved handling of Structured Text comments in function block types
* More reliable package, import, and structured data member resolution
* New validations for circular structured data type references, adapter connection cardinality, and inconsistent package declarations
* Improved Structured Text refactoring and search

### Code Export and Deployment

* Support for additional user-managed source directories that are preserved during code export and integrated into the generated CMake build
* Option to export supported IEC 61499 types as service interface types
* Improved C++ code generation for functions and function function blocks
* Support for overriding the deployed FORTE type name using the `ForteTypeOverride` attribute
* Improved OPC UA deployment robustness and support for larger messages

### Standard Library Updates

* New `E_D_FF_ANY_1` to `E_D_FF_ANY_5` function block types for multi-channel data change detection
* New OPC UA helper functions for constructing identifiers and paths
* New RevolutionPi device type
* Improved `DualHysteresis` behavior
* Updated GPIOChip interface and various corrections to standard library types and functions

### Technology Stack and Infrastructure

* 4diac IDE has been upgraded to Java 25 and Eclipse 2026-12.
* Further modernization efforts include the migration to Eclipse's standard logging infrastructure, extensive externalization of user-facing strings, and a rework of the internal type loading and persistence infrastructure.
* New automated tests for model import/export, type hashes, project builds, validation, and library management, together with automated build verification on Linux, Windows, and macOS, further improve the reliability and maintainability of 4diac IDE.

For further details on the individual changes, see the [4diac IDE 3.4 milestone](https://github.com/eclipse-4diac/4diac-ide/milestone/7).

