.. _cacheplex-create-project:
 
============================
Creating a CachePlex Project
============================
 
A **CachePlex** project is a coherent mesh network built from routers,
CHI and AXI devices. This page explains how to create a CachePlex project,
what the new project contains, and how to create its first topology.
 
The examples use a project named ``user_guide_cacheplex`` (ver.26.12.H).
 
Create the project
==================
 
1. On the **Projects** page, click the **+** button next to the
   **Projects** title. The **Create Project** dialog opens.
2. In **Project Type**, select **CachePlex**.
3. In **Project Name**, enter a name, for example ``user_guide_cacheplex``.
4. Click **Create New**.
 
The message **Project created** appears, and the project is added as the
first card in **My Projects**.
 
Project types
-------------
 
**Project Type** lists all project types. Select **CachePlex** for a
CachePlex project.
 
* Non-Coherent NoC (SIG_NATIVE)
* FlowPlex
* Coherent NoC
* CachePlex
* Integration
 
Project name rules
------------------
 
.. list-table::
   :header-rows: 1
   :widths: 50 50
 
   * - Rule
     - Example
   * - Use only letters, numbers and underscores.
     - ``user_guide_cacheplex``
   * - Do not start the name with a number.
     - ``2_cacheplex`` is not allowed.
 
If the name breaks a rule, the field turns red with the message
*Only alphanumeric characters and underscores are allowed. Project Name
cannot begin with a number.* **Create New** stays disabled until the name
is valid.
 
To close the dialog without creating a project, click **Cancel**.
 
The project card
================
 
The new project card shows the project name, **Created By**,
**Last Updated** and a **CACHEPLEX** tag.
 
.. list-table::
   :header-rows: 1
   :widths: 30 70
 
   * - Icon
     - Action
   * - Star (top right)
     - **Star project** – adds the project to the **Starred** tab.
   * - Status dot
     - Shows the state of the project's tasks, for example
       *No tasks yet*.
   * - Pencil
     - **Edit Project Name**
   * - Folder
     - **Copy Project**
   * - Share
     - **Share Project**
   * - Trash
     - **Delete Project**
 
Click the card to open the project.
 
The CachePlex workspace
=======================
 
A new CachePlex project opens in the **DESIGN** tab with an empty canvas.
 
.. list-table::
   :header-rows: 1
   :widths: 25 75
 
   * - Area
     - Contents
   * - Toolbar
     - **Topology Validation**, **Generate RTL**, **Export RTL** and
       **Download JSON (Internal Use Only)**. Some icons are disabled with
       the tooltip *Feature not available in C-NoC Design View*. The icon
       on the right shows or hides the right panel.
   * - Left panel
     - **Configure Topology**, **Explorer** and **Color Legend**.
   * - Canvas
     - The mesh topology. It is empty until you create a topology.
   * - Right panel
     - **EDIT SYSTEM CONFIG**, or the settings of the selected router.
   * - Bottom tabs
     - **DESIGN** and **ADDRESS MAP**.
   * - Status bar
     - Version (``ver.26.12.H``), project type (``CachePlex``), tasks and
       server connection.
 
Color legend
------------
 
.. list-table::
   :header-rows: 1
   :widths: 30 70
 
   * - Group
     - Colors
   * - Router
     - HN-F w/o L3 (green), HN-F w/ L3 (red), Device Only (blue),
       Repeater (grey)
   * - Device
     - CHI RN (pink), CHI SN (purple), AXI w/ Slave (teal),
       AXI w/ Master (orange)
 
System configuration
====================
 
When nothing is selected, the right panel shows **EDIT SYSTEM CONFIG**. It
has five tabs. Use the arrows next to the tabs to see the tabs that do not
fit.
 
Parameters
----------
 
.. list-table::
   :header-rows: 1
   :widths: 45 25 30
 
   * - Parameter
     - Default
     - Type
   * - CHI Version
     - E.b
     - B, E.b
   * - NoC Address Width
     - 52
     - Read-only
   * - Noc Address Mask Width
     - 24
     - Read-only
   * - NoC Data Width
     - 512
     - Read-only
   * - RSVDC in Request Flit
     - Off
     - Switch
   * - RSVDC in Data Flit
     - Off
     - Switch
   * - DATACHECK in Data Flit
     - Off
     - Switch
   * - POISON in Data Flit
     - Off
     - Switch
   * - 7-Bit Node ID Width
     - Off
     - Switch
   * - MPAM
     - Off
     - Switch
   * - Programmable SAM
     - **On**
     - Switch
   * - Programming Interface
     - Off
     - Switch
   * - Cluster Common Registers
     - Off
     - Switch
   * - Async CC Clock
     - Off
     - Switch
   * - Async Device Clock
     - Off
     - Switch
   * - APB Address Width
     - 32
     - Read-only
   * - APB Data Width
     - 32
     - Read-only
   * - Disable Assertions
     - **On**
     - Switch
   * - Address Translation
     - Off
     - Switch
   * - Async Bridge Ports
     - Off
     - Switch
   * - Performance Monitoring
     - Off
     - Switch
   * - Register Map Generation
     - Off
     - Switch
 
Timing
------
 
.. list-table::
   :header-rows: 1
   :widths: 40 20 40
 
   * - Parameter
     - Default
     - Allowed values
   * - Subtopology Clock Frequency
     - 1200 MHz
     - 0.1 or more, up to 6 decimals
   * - AXI Clock Frequency
     - 1200 MHz
     - 0.1 or more, up to 6 decimals
 
Q/P Channel
-----------
 
.. list-table::
   :header-rows: 1
   :widths: 40 20 40
 
   * - Parameter
     - Default
     - Allowed values
   * - Low Power Interface
     - None
     - None, Q-Channel, P-Channel
   * - CHI Inactive Threshold
     - 10000
     - 0 – 2\ :sup:`32` − 1
   * - AXI Inactive Threshold
     - 500
     - 0 – 2\ :sup:`32` − 1
 
Pipeline
--------
 
.. list-table::
   :header-rows: 1
   :widths: 40 20 40
 
   * - Parameter
     - Default
     - Allowed values
   * - Number of Pipeline Stages
     - 0
     - 0 – 31
 
Interleaving
------------
 
.. list-table::
   :header-rows: 1
   :widths: 40 25 35
 
   * - Parameter
     - Default
     - Allowed values
   * - Interleaved Full Base Address
     - ``0x0_0000_0000_0000``
     - Hexadecimal
   * - Interleaved Full Limit Address
     - ``0x0_0000_0000_0000``
     - Hexadecimal
   * - Interleaved SN Count
     - 0
     - Read-only
   * - Interleaved Step Size
     - 64 Bytes
     - 64, 128, 256, 512 Bytes, 1, 2, 4 KB
   * - Hashed Full Base Address
     - ``0x0_0000_0000_0000``
     - Hexadecimal
   * - Hashed Full Limit Address
     - ``0x0_0000_0000_0000``
     - Hexadecimal
   * - Hashed HN Count
     - 0
     - Read-only
   * - Hashed Step Size
     - 64 Bytes
     - 64, 128, 256, 512 Bytes, 1, 2, 4 KB
 
Create the topology
===================
 
1. In the left panel, under **Configure Topology**, click
   **Create Topology**. A grid opens.
2. Move the pointer over the grid to choose the size of the mesh. The title
   shows the size, for example **Create 2 x 2 Topology**. The largest mesh
   is 16 x 8.
3. Click to create the topology.
 
The canvas shows the routers and the links between them. Each link shows
its width, for example ``512b``. In a 2 x 2 topology, the routers are
``Router_0``, ``Router_1``, ``Router_16`` and ``Router_17``.
 
After the topology is created, the left panel changes:
 
* **Configure Topology** shows **Clear Topology**, which removes the
  topology.
* **Topology Coordinate** shows the **Topology ID** (``0``) and the
  **X-Coordinate** and **Y-Coordinate**.
* **Explorer** lists the routers under **Subtopology**. Click the arrow
  next to a router to expand it.
 
Each router has a green **+** button at each corner. These are covered in
the device configuration pages.
 
Router settings
---------------
 
Click a router on the canvas or in **Explorer**. The right panel shows
**EDIT ROUTER [Router_17]**:
 
* **Router Name** – the name of the router. You can edit it.
* **Device ID** and **Cluster ID** – set by the application, for example
  ``3`` and ``0x11 (17)``.
* **Router Type** – **HN-F w/o L3** (default), **HN-F w/ L3**,
  **Device Only** or **Repeater**. The router color on the canvas follows
  the Color Legend.
* **Hashed Home Node** – switch, off by default.
* **DEVICE PORT**, **INTERCONNECT PORT** and **DIRECTORY CACHE
  CONTROLLER** tabs – the port FIFO and directory settings. For example,
  the device port FIFO pointer widths (Rx/Tx REQ, RSP and DAT) default to
  2, with a range of 1 – 5.
 
Check the new project
=====================
 
Click **Topology Validation** in the toolbar. A new project with only
routers fails these checks:
 
.. code-block:: text
 
   Meets minimum configuration:
     At least 1 Initiator (RN or Master)
     At least 1 Target (SN or Slave)
   Address Map: No blank addresses
     Router_0, Router_1, Router_16, Router_17
 
To fix them, add at least one initiator (CHI RN or AXI Master) and one
target (CHI SN or AXI Slave), then set the address regions of each Home
Node in the **ADDRESS MAP** tab. The **ADDRESS MAP** tab has
**CACHEABLE** and **NON-CACHEABLE** views, each with a
**HOME NODE ADDRESS MAP** and a **SUBORDINATE NODE ADDRESS MAP**.
 
The other checks pass for a new topology:
 
* Topology: No missing router on coordinates
* Topology: No disconnected paths
* Bridges: All bridges positioned at mesh edge
* Bridges: All bridge coordinates differ from active topology coordinates
* Address Map: No base address exceeds its limit address
* Address Map: No HN address blocks overlapping
* Address Map: No SN address blocks overlapping
* Address Map: No Snoopable address blocks overlapping
* Address Map: All address range of SN regions lies within exactly 1 HN
  region
