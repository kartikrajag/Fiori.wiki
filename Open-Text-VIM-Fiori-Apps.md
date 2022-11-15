System Landscape
![image](https://user-images.githubusercontent.com/12990241/201766380-e33e2594-54cc-442f-ba2f-9961d9d0d0d1.png)
SAP ECC Backend
![image](https://user-images.githubusercontent.com/12990241/201766641-318a065d-57c8-49fc-9f0c-81d7b89e10c0.png)
Fiori FES
![image](https://user-images.githubusercontent.com/12990241/201766871-89e69b59-eab3-4fff-8202-7b6581f244c4.png)
The WebUI retrieves data from the technical service /OTX/PF05_DATA comes withthe OpenText Process Fiori Base (OTBCWUI add-on ). The activation of this service is


1. **Invoice Coding Approval Adv.** :CostAssignmentAdvanced?nodeId=PS37_VIM_ECO_INV&wobjType=PS37_PRC_VIM_ECO&workplaceId=WP_INBOX&system=OTBCWUI_BACKEND&letterBox=false&appMode=FS
2. **MyProcessedInvoices** : appMode=FS&workplaceId=WP_INBOX&wobjType=PS03_MY_APP&nodeId=PS03_VIM_APR_PROC_ME&system=OTBCWUI_BACKEND&letterBox=false
3. **Exceptions** : nodeId=PS31_VIM_RG01&wobjType=PS31_VIM_WEB&workplaceId=WP_INBOX&system=OTBCWUI_BACKEND&letterBox=false
4. **ApproveInvoices** : ?nodeId=PS03_VIM_APR_INV&wobjType=PS03_PRC_VIM_APR&workplaceId=WP_INBOX&system=OTBCWUI_BACKEND&letterBox=false
5. **VIM Analytics** : flp#OTBCWUI_PF07_VIM_WEBGUI_VAN-display?sap-ui-tech-hint=GUI
6. **Invoice Management WebGUI Workplace** : sap/bc/ui2/flp#otbcwuipf07bcvimgui-display?sap-ui-tech-hint=GUI

# Front End Server Configuration for these apps:
1. Check whether Backed system is active in FSE in tcode /IWFND/MAINT_SERVICE
![image](https://user-images.githubusercontent.com/12990241/201762709-6589b5bc-3780-4d00-9e96-75505a6ca6d3.png)
2. Import all the foreign transports( from Open Text): a). Adm: Lpd Content DA5K900613 b). 20.4 SPS2 - Lpd Content_D9XK900293
   c). 21.4 Foundtion: LPad Contnt-Copy DA5K900788
3. Import Semantic objects from view /UI2/V_SEMOBJC
    ![image](https://user-images.githubusercontent.com/12990241/202022325-0ef8bdee-03f3-4d6c-aed0-cdd66fef772e.png)



# Backend Server Configuration
1. Activate service /OTX/PF05_DATA in Back-End in tcode /IWFND/MAINT_SERVICE 
2. Check the configuration in /OTX/PF00_IMG