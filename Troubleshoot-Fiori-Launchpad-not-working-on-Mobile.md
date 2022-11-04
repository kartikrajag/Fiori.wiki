1.[Configure Roles with Launchpad Start Authorizations](https://help.sap.com/docs/SAP_NETWEAVER_AS_ABAP_751_IP/a7b390faab1140c087b8926571e942b7/85be3fff35604fa09a1668dd97ef4407.html?version=7.51.1)
3.[Role Authorization Settings](https://blogs.sap.com/2015/07/09/sap-fiori-ll20-role-and-authorization-settings-for-sap-fiori-launchpad/)
4.[Activate OData Services for SAP Fiori Launchpad](https://help.sap.com/fiori_bs2013/helpdata/en/b7/383953fcabff4fe10000000a44176d/content.htm?no_cache=true)

With this Dev URL (I assume this is still the correct URL): it’s looking like we are going to have some issues accessing it with our Dev VPN Tunnel.  I assume it’s probably that 8146 port number that is getting blocked by a firewall somewhere between our VPN servers on your Dev server.  It will likely need a firewall request to get approved and implemented before it can work.  If you know the QA URL that would be useful to check as well (especially if it also runs on a non-standard port).  I assume your Prod URL will run on HTTPS/port 443, correct?

Assuming this is the issue, it will take some time and dependencies on other teams to get resolved, so it would be good to start looking at that sooner than later.
