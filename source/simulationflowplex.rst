.. _flowplex-simulation:
 
===================
Flowplex Simulation
===================
 
The Simulation Engine for Flowplex provides a cycle-accurate validation
workspace to analyze the ultra-low-latency streaming performance, FLIT-level
credit management, and end-to-end flow control of your CXS topologies. It
lets you stress-test high-density, multi-die stream interfaces against
credit-starvation scenarios and dynamic traffic patterns.
 
Simulating CXS topologies lets you measure link utilization and optimize
credit allocation, and catch structural bottlenecks and bridge-level
protocol errors before you generate the synthesizable RTL.
 
Core verification objectives
============================
 
.. list-table::
   :header-rows: 1
   :widths: 30 70
 
   * - Objective
     - Description
   * - Flow control and credit management
     - Verifies FLIT-level credit exchange and recovery from
       credit-starvation states.
   * - Throughput optimization
     - Measures streaming interface efficiency and end-to-end link latency
       across multi-die or chiplet boundaries.
   * - Structural bottleneck isolation
     - Identifies routing congestion points caused by heavy, concurrent CXS
       packet streams.
 
Before you start
================
 
The project must pass **Topology Validation**. If any check fails,
**Run Simulation** is disabled. See :ref:`flowplex-topology-validation`.
 
Open the Simulation panel
=========================
 
1. Open the project and select the **DESIGN** tab.
2. In the toolbar, click **Simulate RTL** (the second icon from the left).
 
The Simulation panel opens over the canvas. To close it, press **Esc** or
click outside the panel.
 
Run a simulation
================
 
1. In **Test Name**, select the test to run:
 
   * ``sanity`` (default)
   * ``baseline``
 
2. Click **Run Simulation**.
 
The run is added to the history table with the status **Pending**, then
**Running**.
 
When Run Simulation is disabled
-------------------------------
 
Hover over **Run Simulation** to see why it is disabled:
 
.. list-table::
   :header-rows: 1
   :widths: 45 55
 
   * - Tooltip
     - What to do
   * - *Disabled for Invalid topology*
     - Fix the failed checks in **Topology Validation**.
   * - *Exceeded the allowed maximum number of pending or running simulate
       requests*
     - Wait for a run to finish, or delete a pending run.
   * - *Feature not available for Trial users*
     - Simulation is not available for trial accounts.
   * - *Feature is not available for your organization*
     - Contact your administrator.
 
Simulation history
==================
 
.. image:: images/cxs_simulate_actions.png
   :alt: Simulation history table with the Actions menu
   :align: center
   :width: 70%
 
Each run is a row in the history table:
 
.. list-table::
   :header-rows: 1
   :widths: 22 78
 
   * - Column
     - Description
   * - **Status**
     - An icon that shows the state of the run. Hover over it to see the
       name. See :ref:`flowplex-simulation-status`.
   * - **Scope**
     - The test that was run, for example ``sanity``.
   * - **Failure Reason**
     - Why the run failed, if it failed.
   * - **Started On**
     - Date and time the run started, for example
       ``17-Dec-2026, 02:15:30 PM``. The table is sorted by this column,
       newest first. Click the header to change the sort order.
   * - **Completed On**
     - Date and time the run finished. Shown only for successful runs.
       Other runs show ``-``.
   * - **Actions**
     - Click the menu icon to view, download or delete the run. See
       :ref:`flowplex-simulation-actions`.
 
Use **Rows per page** (25, 50 or 100) and the arrows at the bottom of the
table to move through the history.
 
.. _flowplex-simulation-status:
 
Run status
----------
 
.. list-table::
   :header-rows: 1
   :widths: 20 80
 
   * - Status
     - Meaning
   * - **Pending**
     - The run is queued.
   * - **Running**
     - The run is in progress. A spinner is shown.
   * - **Success**
     - The run finished. You can view the results.
   * - **Failed**
     - The run did not finish. See **Failure Reason**.
   * - **Stopped**
     - The run was stopped before it finished.
 
.. _flowplex-simulation-actions:
 
Actions
-------
 
.. list-table::
   :header-rows: 1
   :widths: 20 80
 
   * - Action
     - Description
   * - **View Results**
     - Opens the results as a PDF, with the performance summary, run file
       results, latency and the supported tests.
   * - **Download**
     - Downloads the results of the run.
   * - **Delete**
     - Removes the run from the history.
 
**View Results** and **Download** are available only for runs with the
status **Success**. For other runs, hover over the action to see why:
 
* *Task is not finished* – the run is **Pending** or **Running**.
* *Task failed* – the run **Failed**.
* *Feature not available for trial users* – the action is not available for
  your account.


