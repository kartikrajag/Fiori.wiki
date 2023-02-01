1. Create RFC Connections  1. for communication between ECC & FSE, 2. A Trusted connection for Open Text Back-end and Front End 3. RFC ending HTTPS for 
![image](https://user-images.githubusercontent.com/12990241/210812733-0624f2c9-7838-418b-bf1e-24443aad03d0.png)
![image](https://user-images.githubusercontent.com/12990241/214454761-d493ce02-7706-4762-b3b2-a46ed3c4f6d6.png)

## System Aliases

1.Maintain /IWFND/V_DFSYAL - "System Alias"  for "Destination Finder"**

Latest: 20230131:
![image](https://user-images.githubusercontent.com/12990241/215899675-3ee23a3c-75d0-44ad-ba57-b24bda96e4da.png)

Old:
![image](https://user-images.githubusercontent.com/12990241/210820035-07a82750-f923-4776-a425-d597211cba34.png)

2. Maintain : /UI2/V_SYSALIAS - FLP System Alias**
    New: ECCDE6SYSH

![image](https://user-images.githubusercontent.com/12990241/210816641-7219188d-a1f5-48be-8c03-7d7bf0b83586.png)

3. Maintain  /UI2/VC_SYSALIAS  - UI2: Customer System Aliases
New: ECCDE6SYSC

![image](https://user-images.githubusercontent.com/12990241/210816367-4b0d169e-3756-429f-96db-fa350d08a4f7.png)

4. Maintain : /UI2/V_ALIASMAP - UI2: Maintenance of System Alias Mapping

![image](https://user-images.githubusercontent.com/12990241/210817186-36989871-7f0c-4169-9c21-6152934f3f3d.png)

5. Maintain : /UI2/V_ALIASCAT

![image](https://user-images.githubusercontent.com/12990241/210817543-785c0a2c-415c-445c-9be6-18de5e597dff.png)

6. 

## Troubleshooting
7. When launching a tcode from FLP, getting Tcode not found, it seems this is not connecting to backend system (ECC); its launching tcode /OPT/VIM_V2 in FSE itself

   ![image](https://user-images.githubusercontent.com/12990241/210819513-7d243ca1-0e53-4e93-97a5-186da81af94a.png)
  a). Check whether FSE is connected
  b). Errors in Trx. SLG1 NO Service found in name space
     
![image](https://user-images.githubusercontent.com/12990241/210845215-d18c788e-b11c-4ef3-a0b8-ea0e11576c7e.png)
 c). Check in the backend  - No logs found in SLG1 in ECC, the call is not coming into Backend
 d). Check Fiori Tile (Tcode) configuration ( On FSE Open Fiori Admin => find the Catalog where this Catalog is based in (ZVIM_BC) => Go to Target Mapping => Select the tile => goto configuration button at the bottom => check the value for System Alias
![image](https://user-images.githubusercontent.com/12990241/210848688-1efb898b-3e9b-4b58-a9dc-603e3fb1c5f6.png)

 e). What is the System Alias used  => then to what RFC that system Alias(table /IWFND/V_DFSYAL) is connected to (SM59 RFC - DE6CLNT200_HTTPS )
     the https rfc connection throwing this error but its not accurate, check the port, system name,...etc are accurate?
![image](https://user-images.githubusercontent.com/12990241/210848971-956591c2-ff72-4a32-9b8e-12c838cf1bb9.png)
 f). SAP Basis team has fixed RFC error above, and now we are getting 404 error, but its OK, we can assume the RFC is working OK.

8. Check whether the Technical Catalogs Maintained in Back-end referenced in FSE. check sap note 2700282 - How to create an SAP GUI for HTML(WebGUI) tile 
in Fiori Launchpad
 a). The preferred method for maintaing transaction applications is using Fiori App Manager (Mass Maintenance tool in earlier releases; transaction MM_APP), and replicating the catalogs
b). Back-end system :  Transaction MM_APP 
    
![image](https://user-images.githubusercontent.com/12990241/214425245-55dfafab-bf15-457d-aa63-91e35d3b396f.png)

Transaction:/UI2/FLIA.
![image](https://user-images.githubusercontent.com/12990241/215517420-77313589-5e1c-4bee-bf03-b28e32d037ea.png)
-----------------
have you maintained in /UI2/V_ALIASMAP - enter the client, system alias from target mapping and RFC connection. SM59 RFC connection will then be the rfc connection with _HTTP. E.g. Target mapping as S4FIN so you would have the Client + S4FIN + SID in the table and then you would have SID_HTTPS as your RFC in SM59.

Semantic object can be tidied up via /UI2/SEMOBJ (customer semantic object transaction) but it won't be causing system alias issue.
table : /ui2/semobj_sap 
----------------

https://answers.sap.com/questions/711786/transaction-unknown-error-in-fiori.html
SAP Notes: 

Transaction <<<<>>> unknown
1. SAP Note 2522968, 3088123
https://blogs.sap.com/2017/01/20/fiori-remote-content-in-backend-catalogs-technical-base/

sap fiori might be temporarily down or it may have moved permanently to a new web address.
SAP Note: 2622053, 2510639
 
    








  

