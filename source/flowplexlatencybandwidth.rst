.. _flowplex-latency-bandwidth:
 
=====================
Latency and Bandwidth
=====================
 
You can set the intended latency and bandwidth between each Master and
Slave. Enter these values in the **Connectivity** panel on the right side of
the **Overview** tab.
 
Open the Connectivity panel
===========================
 
1. Select the **OVERVIEW** tab.
2. In **Connectivity**, select one of the views:
 
   * **Physical Connectivity**
   * **Port Security**
   * **Latency**
   * **Bandwidth**
 
The panel shows a matrix. Each row is a Master (``M0`` … ``M7``) and each
column is a Slave (``S0`` … ``S7``). Each cell is the path from that Master
to that Slave.
 
.. tip::
 
   If the design has many Slaves, scroll the matrix to the right to see all
   columns.
 
Matrix cells
============
 
In the **Latency** and **Bandwidth** views, each cell has two fields:
 
.. list-table::
   :header-rows: 1
   :widths: 20 25 55
 
   * - Field
     - Color
     - Description
   * - Top
     - Orange
     - Intended **write** value
   * - Bottom
     - Teal
     - Intended **read** value
 
An empty field shows a dash and the unit, for example ``–cc`` or ``–bps``.
 
Hover over a cell to see a summary of its values, for example::
 
   M1 to S1
   Write latency: 3cc
   Read latency: Not set
 
Set latency
===========
 
Latency is in clock cycles (``cc``).
 
1. In **Connectivity**, select **Latency**.
2. Find the cell for the Master (row) and Slave (column).
3. Click the top field and enter the intended write latency.
4. Click the bottom field and enter the intended read latency.
 
Enter a whole number. For example, enter ``3`` for 3 clock cycles. Letters
are not accepted.
 
Set bandwidth
=============
 
Bandwidth is in bits per second (``bps``). Use a suffix for the scale.
 
1. In **Connectivity**, select **Bandwidth**.
2. Find the cell for the Master (row) and Slave (column).
3. Click the top field and enter the intended write bandwidth.
4. Click the bottom field and enter the intended read bandwidth.
 
Examples:
 
.. list-table::
   :header-rows: 1
   :widths: 30 70
 
   * - Input
     - Value
   * - ``12.5G``
     - 12.5 Gbps
   * - ``800M``
     - 800 Mbps
 
Clear a value
=============
 
Click the field, delete the value, then click outside the field. The
tooltip shows **Not set** for that value.
 
.. note::
 
   Latency and bandwidth values are set in the Overview tab only. They do
   not appear in the Edit panels of the Design tab.
 
