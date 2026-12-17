.. _flowplex-clock-frequency:
 
===============
Clock Frequency
===============
 
Clock frequencies are set in the **DESIGN CONSTRAINTS** section of the right
panel in the **Design** tab. There are two levels:
 
* **Design level** – the fabric clock and the APB register port clock.
* **Port level** – the clock of each ingress (``Ix``) or egress (``Ex``)
  port.
 
All clock fields have the same limits:
 
* Minimum: 1
* Maximum: 10000
* Up to 6 decimal places
* Unit: **MHz** or **GHz**
* Default: 1000 MHz
 
Design-level clocks
===================
 
1. Select the **DESIGN** tab.
2. Click an empty area of the canvas. The right panel shows
   **SYSTEM CONFIG**, **DESIGN CONSTRAINTS** and **ADDRESS MAP**.
3. In **DESIGN CONSTRAINTS**, set the clocks:
 
.. list-table::
   :header-rows: 1
   :widths: 25 75
 
   * - Parameter
     - Description
   * - ``FAB_CLK_MHZ``
     - Fabric clock frequency.
   * - ``APB_CLK_MHZ``
     - APB register port (``PCLK_prog``) clock frequency. There is one per
       design.
 
4. Select the unit (**MHz** or **GHz**) from the list next to each value.
 
.. _flowplex-clock-port:
 
Port-level clock
================
 
1. Select the **DESIGN** tab.
2. Click a port, for example ``Ix1`` or ``Ex1``.
3. The right panel shows **Edit Ix [M1]** or **Edit Ex [S1]**, followed by
   **DESIGN CONSTRAINTS**.
4. In **DESIGN CONSTRAINTS**, set ``CLK_MHZ`` and select the unit.
 
``CLK_MHZ`` is the port clock frequency. It is used for the synthesis SDC
only. Decimals are allowed, for example ``533.33``.
 
.. note::
 
   * When ``IS_SAME_CLK`` is on for the port, the port runs on the fabric
     clock and ``CLK_MHZ`` is not used.
   * If no value is given, the SDC uses a 1.0 ns placeholder period for this
     clock.
 
.. tip::
 
   To work with the Design Constraints while the port parameters are long,
   collapse the **Edit Ix** or **Edit Ex** section with the arrow on its
   header.
 
CXS ports have the same ``CLK_MHZ`` setting. See :ref:`flowplex-cxs`.
