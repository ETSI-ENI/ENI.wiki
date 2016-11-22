******Q. Explain how interfaces that are defined elsewhere on NBI are being used here**

* If they need to be modified, they will be modified in the body that owns them 
* Explain the reuse of the NBI work from IETF SUPA and L3SM

     * The SUPA work is underway is a draft RFC. Identified revisions will cause input to the RFC process.

     * The L3SM work is in Published RFC phase. Identified issues will cause new and informational RCFs to be worked on to complement the work.

![](https://cloud.githubusercontent.com/assets/23520119/20488733/1074fb28-b000-11e6-8fda-b89f27eaf68c.png)

A. IETF SUPA does not (yet) define interfaces. It defines an information model and a YANG data model.While one could build interfaces, that is currently not covered inthe current SUPA charter. Same with L3SM, L2SM, and I2NSF.

ENI can use the output of all of these WGs (and others,such as I2RS), but as input to its models.

The important part of ENI is that it is model-driven. Hence, it can incorporate anymodel (IETF, MEF, ONF, etc.). The functionof the ENI logic is to interpret the modelsand incorporate them into its framework asknowledge.

Q.	**Show ENI is not reinventing the wheel and that we are reusing work that is being done in other SDOs and reusing legacy systems**?

![](https://cloud.githubusercontent.com/assets/23520119/20488779/351016ca-b000-11e6-80d1-0d7596e334ae.png)

1. Working to analyse the automation needs
1. Liaise and improve interfaces in the interface specification SDOs

Q.	**Show the Growth Path of Network Intelligence**

Q.	**Assuming that MEF will define the Policy related topics that are similar to ENI:**
**a.	Will MEF work on the Same Policy topics?**
**b.	Who will define the Lexicon of terms?**
**c.	Why start a new ISG if MEF is going to do the work?**

Regarding Operator Experience:

* NO SDO is doing anything on operator experience.
* The MEF LSO is a great starting place, but the place where operator experience would be addressed is in the SOF, 
* The Work in MEF LSO is currently under development. Huawei (John) is the editor of the SOF,  
* Currently, there are no plans or proposals to address operator experience in it.
* SUPA obviously has nothing to do with operator experience.

![](https://cloud.githubusercontent.com/assets/23520119/20488754/26e76210-b000-11e6-94ef-bf458e5ee1ab.png)

Regarding Policy:

* Most SDOs do not have a policy info or data model.

* The only three that are known of that do are the IETF, TMF, and the MEF.

* Of these, the TMF model is focused on traditional NMF manual networks.

* The IETF SUPA model is a great model. However, it ONLY models imperative policies. Everyone wants "intent", but intent is the exact opposite of imperative (i.e., intent is declarative).

* The MEF PDO (Policy-driven Orchestration) project that I lead will start with the latest version of SUPA, and then add in declarative (and possibly other types of) policies. However, there is a second important difference: the MEF PDO will relate policies explicitly to its orchestration architecture. The IETF SUPA model is not related to any architecture.

* In addition, most SDOs do not have an orchestration architecture specified at this level of detail, and of those that do  (NFV, ONF), neither has a policy model.

Q.	**Will the Interfaces from/to the network intelligent engine be specified: to be generic, and used in any deployment scenario (MEC/NFV/MEF/SDN Controller), or**

Q.	**Will the Interfaces from/to the network intelligent engine be specified: to be specific for each deployment scenario?**

**A. The interfaces need to be specified in a Generic way**

Q.	**Which SDO will standardise this interface; will it be generic or specific?**
**a.	If generic; which SDO will standardise the generic interface?**
**b.	If specific; which SDOs will standardise the specific interfaces, and the interworking?**

**A. This needs to be worked out: as multiple expertise will be needed: Generic specification using a self learning AI approach and liaison to individual areas of expertise is expected.**

Q.	**What is the role for ISG ENI: on the specification: generic or specific interface?**

**A. This needs to be worked out: as multiple expertise will be needed: Generic specification using a self learning AI approach and liaison to individual areas of expertise is expected.**

Q.	**A Generic interface is more efficient, in terms of usability:**
**a.	Who has the knowledge to fit all the deployment scenarios?**

A. Liaison and cooperation are the preferred ways to proceed.

