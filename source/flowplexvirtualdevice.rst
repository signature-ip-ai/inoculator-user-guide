.. _flowplex-virtual-devices:
 
===============
Virtual Devices
===============
 
A **Virtual Device** is an additional Slave device that shares the port of
an existing Slave. The existing Slave is the **Parent Device**. A Virtual
Device has its own entry in the Address Map, but it uses the same egress
port, SIM and routes as its Parent Device.
 
The example on this page uses the ``user_guide_flowplex`` project, where
``S7`` has one Virtual Device, ``S7_vdev8``.
 
Add a Virtual Device
====================
 
1. Select the **OVERVIEW** tab.
2. In **Interfaces**, click the Slave row that will be the Parent Device,
   for example ``S7``. The row is highlighted.
3. Click the green **+** icon at the end of the row
   (tooltip: *Add Virtual Device*).
 
The Virtual Device is added in a new row under its Parent Device:
 
.. list-table::
   :header-rows: 1
   :widths: 10 25 25 25
 
   * - #
     - Name
     - Interface Protocol
     - Port Data Width
   * - 7
     - S7
     - AXI4
     - 256
   * - ↳ 8
     - S7_vdev8
     - AXI4
     - 256
 
* The **↳** arrow shows that the row is a Virtual Device of the row above it.
* The name is ``<Parent Device>_vdev<number>``, for example ``S7_vdev8``.
* The **Interface Protocol** and **Port Data Width** are taken from the
  Parent Device. They are shown as plain text and cannot be changed on the
  Virtual Device row.
 
.. note::
 
   **Total Slaves** at the top of the Overview tab and
   **Number of Slaves** in **SYSTEM CONFIG** do not count Virtual Devices.
 
.. note::
 
   The application can show this message when you add a Virtual Device:
   *Adding Virtual Devices may require reestablishing Routing Table entries
   for this Parent Device to reflect new Virtual Devices.*
 
Delete a Virtual Device
=======================
 
1. In **Interfaces**, click the Virtual Device row, for example
   ``S7_vdev8``.
2. Click the red **trash** icon in the Slaves toolbar.
 
When a Virtual Device row is selected, the delete icon is the only toolbar
action available.
 
Changes in the right panel
==========================
 
Adding a Virtual Device changes the right panel of the **DESIGN** tab.
 
Address Map
-----------
 
The Virtual Device gets its own row in **ADDRESS MAP**, after the Slaves:
 
.. list-table::
   :header-rows: 1
   :widths: 30 40 30
 
   * - Slave Interface
     - Base
     - Size
   * - S7
     - ``0x``
     - 1 B
   * - S7_vdev8
     - ``0x``
     - 1 B
 
Set the **Base** and **Size** of the Virtual Device in the same way as for a
Slave. See :ref:`flowplex-address-map`.
 
.. important::
 
   A Virtual Device needs a valid address. Until you set it, the project
   status checklist (the red icon at the left of the toolbar) lists the
   Virtual Device under **Address Map: Must be valid** →
   **No slave with blank address**. Its range must also not overlap with
   other Slaves or Virtual Devices.
 
Edit Ex panel of the Parent Device
----------------------------------
 
Click the egress port of the Parent Device, for example ``Ex7``. In
**Edit Ex [S7]**, the ``USE_ADDR_TRANS_SLV`` switch is disabled, with the
tooltip:
 
   *USE_ADDR_TRANS_SLV cannot be enabled while this slave has Virtual
   Devices.*
 
To use address translation on this Slave, delete all of its Virtual Devices
first. See :ref:`flowplex-sim-addr-trans`.
 
What does not change
====================
 
* **Canvas** – no new block is added. The Virtual Device uses the egress
  port, SIM and Slave block of its Parent Device (``Ex7`` → ``SIM_7`` →
  ``S7``).
* **Routing Table** – no new routes are added. The Virtual Device uses the
  routes of its Parent Device (``Ix0 → Ex7`` … ``Ex7 → Ix7``).
* **Connectivity matrix** – the Physical Connectivity, Port Security,
  Latency and Bandwidth views show only the Parent Device column (``S7``).
