[dCache RPM and 2 SRM jars](https://drive.google.com/drive/folders/1CJcKE4z3LhpqDe1F86W2U1xaMJPxEmOA?usp=sharing)# dCache delegation patch 


## Issue

* dCache gridsite delegation that stores delegated credential is broken essentially at the level of constructing SQL statement that interprets absence of a role as requirement of null role. 
* this is the patch that fixes the problem https://rb.dcache.org/r/11096/

* RPMS 

[dCache RPM and 2 SRM jars](https://drive.google.com/drive/folders/1CJcKE4z3LhpqDe1F86W2U1xaMJPxEmOA?usp=sharing)


* Deployment

Stop dCache and deploy RPM on the nodes that runs srmmanager and WevDAV doors. Start dCache. 
