[dCache RPM and 2 SRM jars](https://drive.google.com/drive/folders/1CJcKE4z3LhpqDe1F86W2U1xaMJPxEmOA?usp=sharing)# dCache delegation patch 


## Issue

* dCache gridsite delegation that stores delegated credential is broken essentially at the level of constructing SQL statement that interprets absence of a role as requirement of null role. 
* this is the patch that fixes the problem patch https://rb.dcache.org/r/11096/

* RPMS and Jars

[dCache RPM and 2 SRM jars](https://drive.google.com/drive/folders/1CJcKE4z3LhpqDe1F86W2U1xaMJPxEmOA?usp=sharing)


* Deployment

 Either stop dCache and deploy RPM on the node that runs srmmanager or replace 
```/usr/share/dcache/classes/srm-common*jar``` and ```/usr/share/dcache/classes/srm-server*jar``` w/ 
the above two jar files and then restart only srmmanager. 
