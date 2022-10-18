# Single Sign On (SSO) with Fiori Launchpad
Configuration of single sign on (SSO) with Fiori Launchpad and PingID as the Identity Provider (IDP).
## Assumptions
 1. PingID configured successfully and that the domain used is managed and has been validated by PingID
 2. The reader can log in successfully to PingID and has administration rights to create SAML Apps
 3. SAP Fiori Launchpad has already been configured and working with SSL.

## Below Parameters needs to be configured in Fiori System
<html>
<body>
<!--StartFragment-->

Parameter Name | Dynamic parameter | Default Value | Required Value
-- | -- | -- | -- |
login/create_sso2_ticket | Yes | 3 | 2 |
login/accept_sso2_ticket | Yes | 1 | 1 |
login/ticketcache_entries_max | No | 1000 | 1000 |
login/ticketcache_off | No | 0 | 0 |
login/ticket_only_by_https | Yes | 0 | 0 |
icf/set_HTTPonly_flag_on_cookies | Yes | 3 | 3 |
icf/user_recheck | Yes | 0 | 0 |
http/security_session_timeout | Yes | 1800 | 1800 |
http/security_context_cache_size | No | 2500 | 2500 |
rdisp/plugin_auto_logout | Yes | 1800 | 1800 |
rdisp/autothtime | Yes | 60 | 60 |

<!--EndFragment-->
</body>
</html>

## Below two SICF services needs to be activated, if already not active
 **Common Domain Cookie external service**
 **SAML 2.0 End Point**

![image](https://user-images.githubusercontent.com/12990241/196275059-723b5d8b-f399-43da-9c72-2dbf93d81182.png)

## Configuring SAML on SAP Fiori
