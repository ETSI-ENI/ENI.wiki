**Q. Explain how interfaces that are defined elsewhere on NBI are being used here**

* If they need to be modified, they will be modified in the body that owns them 
* Explain the reuse of the NBI work from IETF SUPA and L3SM

     * The SUPA work is underway is a draft RFC. Identified revisions will cause input to the RFC process.

     * The L3SM work is in Published RFC phase. Identified issues will cause new and informational RCFs to be worked on to complement the work.

A. IETF SUPA does not (yet) define interfaces. It defines an information model and a YANG data model.While one could build interfaces, that is currently not covered inthe current SUPA charter. Same with L3SM, L2SM, and I2NSF.

ENI can use the output of all of these WGs (and others,such as I2RS), but as input to its models.

The important part of ENI is that it ismodel-driven. Hence, it can incorporate anymodel (IETF, MEF, ONF, etc.). The functionof the ENI logic is to interpret the modelsand incorporate them into its framework asknowledge.

Q.	**Show ENI is not reinventing the wheel and that we are reusing work that is being done in other SDOs and reusing legacy systems**?

1. Working to analyse the automation needs
1. Liaise and improve interfaces in the interface specification SDOs

Q.	**Show the Growth Path of Network Intelligence**

Q.	**Assuming that MEF will define the Policy related topics that are similar to ENI:**
**a.	Will MEF work on the Same Policy topics?**
**b.	Who will define the Lexicon of terms?**
**c.	Why start a new ISG if MEF is going to do the work?**

Q.	Will the Interfaces from/to the network intelligent engine be specified: to be generic, and used in any deployment scenario (MEC/NFV/MEF/SDN Controller), or

Q.	Will the Interfaces from/to the network intelligent engine be specified: to be specific for each deployment scenario?

Q.	Which SDO will standardise this interface; will it be generic or specific?
a.	If generic; which SDO will standardise the generic interface?
b.	If specific; which SDOs will standardise the specific interfaces, and the interworking?

Q.	What is the role for ISG ENI: on the specification: generic or specific interface

Q.	A Generic interface is more efficient, in terms of usability:
a.	Who has the knowledge to fit all the deployment scenarios?
