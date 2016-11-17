**Q: Are these KPIs only on network service level, or do they also cover resource management level?**

* KPIs are performance measures on the network, service and fulfilment, assurance, billing, 
* Assume measures need to be transferred and used to analyse
* KPIs may be the resultant measures
* Big data analytics may be used to verify meeting the KPIs and KQIs: Big Data analytics are used to determine if the KPIs/KQIs are being met or not.

The 4 principles are controlled by Policy. Big Data Analytics are used to feed data into the policy-based control loop, and the decisions are made by policy.

1. Control which data from which devices are used to calculate KQIs and KPIs,
1. Control what type of data is used (e.g., should the data be delivered raw, or filtered, or correlated, or transformed somehow),
1. Control which apps and processes are used in the transformation process,
1. Control which actions to take in response to information pertaining to KPIs and KQIs.
Not the opposite way round: hence the control loop of machine learning.

**Q: Show the relation of the ISG ENI (and in particular the Intelligent engine) with work that is being done by other SDOs and other initiatives (relation to MANO, ONF SDN controller, MEC Orchestrator, etc.)**

Need an architecture that shows how ENI sits within the eco system of the evolving NFV, SDN, MANO, MEF & MEC.

* As seen MEC on the later illustration MEC is within the CPE & Access Network. It is therefore expected to have a limited relation to ENI. 

The figure in the white paper and slide deck are very general

* A new illustration is depicted in the following slides

**Q: how ENI sits within the eco system of the evolving NFV & MANO**

* The Network Big Data Analysis module of ENI collects the information of MANO’s resource description and  dynamic resource to include complete meta-data and data for lifecycle management of the virtual environment. The output of Network Big Data Analysis can be used to act on service / policy / resource (consistent with MANO) as well as engineering rules, recipes for various actions, policies and processes. 

* There is no closed control loop in MANO. However, the important thing is that the NIE is OUTSIDE of the MANO elements, not inside three. This addresses compatibility and avoids rebuilding MANO components!

