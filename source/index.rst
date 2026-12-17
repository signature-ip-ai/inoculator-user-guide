==================================
Inoculator User Guide
==================================

Welcome to the official iNoCulator documentation. iNoCulator is a comprehensive design and configuration platform for Network-on-Chip (NoC) architectures, supporting both NC-NoC and C-NoC workflows.

Use the quick links below to jump straight to your workspace or explore the full navigation in the sidebar.

--------------------------------------------------------------------------------

.. grid:: 3
   :gutter: 3

   .. grid-item-card:: 🚀 Getting Started
      :link: getstarted
      :link-type: doc

      New to iNoCulator? Set up your environment, manage projects, and learn the basic features.
      
      * :doc:`introduction`
      * :doc:`getstarted`
      * :doc:`projectspage`
      * :doc:`quicklinks`

   .. grid-item-card:: ⚙️ NC-NoC Workflow
      :link: createprojectncnoc
      :link-type: doc

      Step-by-step documentation for configuring, simulating, and implementing NC-NoC designs.

      * :doc:`createprojectncnoc`
      * :doc:`createprojectflowplex`
      * :doc:`uploadtopology`
      * :doc:`systemconfig`

   .. grid-item-card:: 🌐 C-NoC Workflow
      :link: createprojectcnoc
      :link-type: doc

      Complete guide to C-NoC workflows, from system configuration to final RTL generation.

      * :doc:`createprojectcnoc`
      * :doc:`cnocsystemconfig`
      * :doc:`cnoctopology`

.. grid:: 3
   :gutter: 3

   .. grid-item-card:: 🔑 Account & Access
      :link: login
      :link-type: doc

      Manage your user profile, request access, configure OTP, and manage team invitations.

      * :doc:`login`
      * :doc:`requestaccess`
      * :doc:`otp`
      * :doc:`inviteuser`

   .. grid-item-card:: 🛠️ Troubleshooting & FAQ
      :link: faqs
      :link-type: doc

      Resolve credential errors, handling expired accounts, and find answers to common questions.

      * :doc:`expiredaccount`
      * :doc:`expiredlink`
      * :doc:`duplicateemail`
      * :doc:`forgotpassword`

   .. grid-item-card:: 📚 Resources & History
      :link: appendix
      :link-type: doc

      Access the appendix, quick links, and review the framework modification history.

      * :doc:`appendix`
      * :doc:`quicklinks`
      * :doc:`modificationhistory`

--------------------------------------------------------------------------------

.. All of your original content is kept here intact. By adding `:hidden:`, 
   the full nested tree populates your sidebar beautifully, but doesn't 
   clutter your main landing page.

.. toctree::
   :maxdepth: 2
   :hidden:
   :caption: Overview
   

   introduction
   getstarted
   projectspage

.. toctree::
   :maxdepth: 2
   :hidden:
   :caption: Account Management
   

   requestaccess
   inviteuser   
   activateaccount
   login
   otp
   logout

.. toctree::
   :maxdepth: 2
   :hidden:
   :caption: Project Management and Exporting Project

   sharedproject
   deleteproject
   searchproject
   exportpackage
   copyproject
   

.. toctree::
   :maxdepth: 2
   :hidden:
   :caption: Non-Coherent NoC (Sig-Native)

   createprojectncnoc
   uploadtopology
   ncnocdesigntab
   accessmap
   addressinterleaving
   addressmap
   autoplace
   autoroute
   bridgeconfiguration
   componentsandexplorer
   generatertlandtb
   initiatorconfiguration
   networkviewtab
   projectoverview
   routerconfiguration
   targetconfiguration  
   subtopologyconfiguration
   topologyvalidation   
   simulation
   systemconfig
   registermap
   virtualconfiguration
   implement
   floorplan

.. toctree::
   :maxdepth: 2
   :hidden:
   :caption: Flowplex

   createprojectflowplex
   projectoverviewflowplex
   flowplexdesigntab
   simulationflowplex
   flowplexoverview
   flowplexmimconfig
   flowplexsimconfig
   flowplexlinkportconfig
   flowplexaddressmap
   flowplexrouting
   flowplexvirtualdevice
   flowplexlatencybandwidth
   flowplexclockfrequency
   flowplexvalidation



.. toctree::
   :maxdepth: 2
   :hidden:
   :caption: C-NoC Design Workflow
   

   createprojectcnoc
   cnocaddressmap
   cnocinterleaving
   c2cbridge
   cnocdevice
   cnocgeneratertlandtb
   cnoctopology
   cnocrouter
   cnocregistermap
   cnocsystemconfig
   cnoctopologyvalidation

.. toctree::
   :maxdepth: 2
   :hidden:
   :caption: Integration Project Workflow

   integrationproject

.. toctree::
   :maxdepth: 2
   :hidden:
   :caption: CachePlex Workflow

   createcacheplex

.. toctree::
   :maxdepth: 2
   :hidden:
   :caption: Troubleshooting
   

   invalidcredentials
   forgotpassword
   duplicateemail
   expiredaccount
   expiredlink
   suspendedaccount

.. toctree::
   :maxdepth: 2
   :hidden:
   :caption: Support & Resources
   

   faqs
   quicklinks
   appendix

.. toctree::
   :maxdepth: 1
   :hidden:
   :caption: Reference
   

   modificationhistory
