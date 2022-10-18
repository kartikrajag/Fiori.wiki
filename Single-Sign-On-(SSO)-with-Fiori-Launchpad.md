# Single Sign On (SSO) with Fiori Launchpad
Configuration of single sign on (SSO) with Fiori Launchpad and PingID as the Identity Provider (IDP).
## Assumptions
 1. PingID configured successfully and that the domain used is managed and has been validated by PingID
 2. The reader can log in successfully to PingID and has administration rights to create SAML Apps
 3. SAP Fiori Launchpad has already been configured and working with SSL.

## Below Parameters needs to be configured in Fiori System

![image](https://user-images.githubusercontent.com/12990241/196456416-c5623e82-a28b-4467-ae01-fdd2e95332e1.png)

## Below two SICF services needs to be activated, if already not active
 **Common Domain Cookie external service**
 **SAML 2.0 End Point**

![image](https://user-images.githubusercontent.com/12990241/196275059-723b5d8b-f399-43da-9c72-2dbf93d81182.png)

## Configuring SAML on SAP Fiori
