.. _flowplex-topology-validation:
 
===================
Topology Validation
===================
 
**Topology Validation** checks the project for problems before you export
or simulate the RTL. Its icon is the first icon on the left of the toolbar.
 
.. list-table::
   :header-rows: 1
   :widths: 30 70
 
   * - Icon
     - Meaning
   * - Green check
     - All checks pass.
   * - Red exclamation mark
     - One or more checks fail.
 
Open the checklist
==================
 
1. Click the **Topology Validation** icon in the toolbar.
2. A checklist opens. Each check has a green check (pass) or a red
   exclamation mark (fail). Failed checks list the items that cause the
   failure.
3. Fix the listed items, then open the checklist again to confirm.
 
To close the checklist, press **Esc** or click outside it.
 
Checks
======
 
.. list-table::
   :header-rows: 1
   :widths: 35 65
 
   * - Check
     - How to fix a failure
   * - **Topology: Meets minimum configuration**
 
       * At least 1 Master
       * At least 1 Slave
       * At least 1 Connection
     - Add Masters and Slaves on the **OVERVIEW** tab, then use
       **Create Network** in **Topology Controls** to create the
       connections.
   * - **Interfaces: Must be connected**
     - Make sure every Master and Slave is connected to the network.
   * - **Connections: Must be consistent w/ connectivities**
     - Make sure the connections on the canvas match the
       **Physical Connectivity** matrix on the **OVERVIEW** tab.
   * - **Linkports: Must be fully connected**
     - Connect each Linkport. See :ref:`flowplex-linkport`.
   * - **Address Map: Must be valid**
 
       * No slave with blank address
       * No address greater than NoC Address Width
       * No address blocks overlapping
     - In the **ADDRESS MAP**, set a **Base** for every Slave and Virtual
       Device that is listed. Keep every address within the NoC Address
       Width, and make sure no two ranges overlap. See
       :ref:`flowplex-address-map`.
   * - **Routing Table: All connectivities routed**
     - Open **Configure Routes** and add the missing routes, or click
       **Generate Routes**. See :ref:`flowplex-routing-table`.
   * - **Routing Table: All linkports have routes**
     - Add at least one route through each listed Linkport. See
       :ref:`flowplex-routing-table`.
 
Example
=======
 
In the ``user_guide_flowplex`` project, the checklist shows these failures:
 
.. code-block:: text
 
   Address Map: Must be valid
     No slave with blank address
       S2, S3, S4, S5, S6, S7, S7_vdev8
     No address blocks overlapping
       S0 address block overlaps with S1
   Routing Table: All linkports have routes
     Lx0
     Lx1
 
To fix them:
 
* Set a **Base** for ``S2`` to ``S7`` and for the Virtual Device
  ``S7_vdev8``. To fill all empty addresses at once, turn on
  **Autofill Addresses** below the Address Map. It fills empty addresses
  only and does not overwrite existing addresses.
* Change the **Base** of ``S0`` or ``S1`` so that their ranges do not
  overlap.
* Add routes through ``Lx0`` and ``Lx1`` in the Routing Table.
 
.. tip::
 
   Topology Validation is always available from the toolbar. Check it after
   each change to the interfaces, connections, address map or routes.
