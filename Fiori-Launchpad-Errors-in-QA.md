
1. In QA Fiori Launchpad is showing errors in some of the Apps due to Some services are not active/ System Aliases are not created,...etc
   
![image](https://user-images.githubusercontent.com/12990241/200356001-a09ebcb2-2011-46ac-8e67-d8e4c3171f53.png)
The debug shows some SICF services are not active, activated those services, but still it shows erorrs
![image](https://user-images.githubusercontent.com/12990241/200356589-9cf0dde3-d6cd-4578-bc5a-9704f49da3cc.png)
2. Activated services : pf05_data; ps33_data_srv
   ![image](https://user-images.githubusercontent.com/12990241/200354489-6379f586-5537-448a-b174-3be5d8b74918.png)
3. Now getting error: Fiori QA FSE:/IWFND/ERROR_LOG   
   ![image](https://user-images.githubusercontent.com/12990241/200355027-3cdea27e-8530-4f41-b62e-92a20db49b6f.png)
  The client settings of your productive client do not allow changes of client-specific objects. As a result you find that table /IWFND/V_DFSYAL can not be maintained. Opening the productive client to allow changes is usually not an option.
4. System Aliases (table SM30: /IWFND/V_DFSYAL)
    ![image](https://user-images.githubusercontent.com/12990241/200370833-b5270c62-1a14-4d1d-b450-af55fa29c6ff.png)
5. SPRO configuration
   ![image](https://user-images.githubusercontent.com/12990241/200371729-e04a0246-94d2-421e-9313-ab3f4c143e77.png)

6. System Alease is not maintained in table /IWFND/V_DFSYAL but maintained in /IWFND/C_MGDEAM  
   ![image](https://user-images.githubusercontent.com/12990241/200649924-84a20191-a984-4201-b18f-798c779fae87.png)
7. This can be only manual activity in DEV FSE; because it refers to RFC destination which is system dependent, otherwise we have to create multiple RFCs from DEV
    ![image](https://user-images.githubusercontent.com/12990241/200654596-f3ecf2d1-fa1b-4228-bdc4-7ff745eaeeba.png)
8. Maintain System Aliases without client open in PROD. (We chose to create TRs in QA and PROD)
   ![image](https://user-images.githubusercontent.com/12990241/200655607-d9779580-5ea2-47c1-9475-f861a8d9591f.png)
9. Check Semantic Object
10. Maintain below tables from Config.
       /UI2/V_SYSALIAS
       /UI2/V_ALIASCAT
       /UI2/V_ALIASMAP

       /UI2/VC_ALIASCAT
       /UI2/VC_SYSALIAS
       
       
      
11. The Services related to the three OT apps  
      ![image](https://user-images.githubusercontent.com/12990241/203191774-8a6c35f3-c338-4563-bee1-b21ef0a7d2a5.png)
12. Catalogs Maintained: /ui2/flpcm_cust
    ![image](https://user-images.githubusercontent.com/12990241/203195631-2b39a733-5e64-4ad7-b718-3a6f2ee47962.png)
13. Assign Below Roles to mitigate Errors on FLP
     FIORI_BACKEND
     U_VIM_ENDUSER
     VIM_GEN_ROLE
14. Issue Transaction not displayed

![image](https://user-images.githubusercontent.com/12990241/208947813-889dbebb-79f0-4d08-9b19-fdba673e0ff6.png)

15. Activate Service : SUI_TM_MM_APP (Mass Maintenance App Target Mapping)
16. App Descriptors: Preselection : Run Service L: https://swamf1ci.swacorp.com:8171/sap/bc/webdynpro/sap/sui_tm_mm_app
17. Run Tcode: /UI2/APPDESC_GET
    
![image](https://user-images.githubusercontent.com/12990241/209077755-0c012660-c4f3-457e-858c-e24e9c883030.png)
18. Tiles with Tcodes are showing error : swame5ci.swacorp.com sent an invalid response.
    Even though HTTPS RFC and their System Aliases are maintained .
    It showing Error in /IWFND/APPS_LOG on Front End server
![image](https://user-images.githubusercontent.com/12990241/209078753-75399d36-3370-4ec3-a783-27f6b439d5d6.png)

19. 



      



    


