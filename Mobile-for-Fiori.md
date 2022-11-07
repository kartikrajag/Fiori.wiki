
1. On Launchpad , some Apps are showing in Error status
   
![image](https://user-images.githubusercontent.com/12990241/200356001-a09ebcb2-2011-46ac-8e67-d8e4c3171f53.png)
The debug shows some SICF services are not active, activated those services, but still it shows erorrs
![image](https://user-images.githubusercontent.com/12990241/200356589-9cf0dde3-d6cd-4578-bc5a-9704f49da3cc.png)


1.[Configure Roles with Launchpad Start Authorizations](https://help.sap.com/docs/SAP_NETWEAVER_AS_ABAP_751_IP/a7b390faab1140c087b8926571e942b7/85be3fff35604fa09a1668dd97ef4407.html?version=7.51.1)
3.[Role Authorization Settings](https://blogs.sap.com/2015/07/09/sap-fiori-ll20-role-and-authorization-settings-for-sap-fiori-launchpad/)
4.[Activate OData Services for SAP Fiori Launchpad](https://help.sap.com/fiori_bs2013/helpdata/en/b7/383953fcabff4fe10000000a44176d/content.htm?no_cache=true)
5. Activated services : pf05_data; ps33_data_srv
   
![image](https://user-images.githubusercontent.com/12990241/200354489-6379f586-5537-448a-b174-3be5d8b74918.png)
6. Now getting error: Fiori QA FSE:/IWFND/ERROR_LOG
   
![image](https://user-images.githubusercontent.com/12990241/200355027-3cdea27e-8530-4f41-b62e-92a20db49b6f.png)
  

With this Dev URL (I assume this is still the correct URL): it’s looking like we are going to have some issues accessing it with our Dev VPN Tunnel.  I assume it’s probably that 8146 port number that is getting blocked by a firewall somewhere between our VPN servers on your Dev server.  It will likely need a firewall request to get approved and implemented before it can work.  If you know the QA URL that would be useful to check as well (especially if it also runs on a non-standard port).  I assume your Prod URL will run on HTTPS/port 443, correct?

Assuming this is the issue, it will take some time and dependencies on other teams to get resolved, so it would be good to start looking at that sooner than later.
