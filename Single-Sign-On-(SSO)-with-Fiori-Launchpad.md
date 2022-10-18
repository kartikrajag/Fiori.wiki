# Single Sign On (SSO) with Fiori Launchpad
Configuration of single sign on (SSO) with Fiori Launchpad and PingID as the Identity Provider (IDP).
## Assumptions
 1. PingID configured successfully and that the domain used is managed and has been validated by PingID
 2. The reader can log in successfully to PingID and has administration rights to create SAML Apps
 3. SAP Fiori Launchpad has already been configured and working with SSL.

## Below Parameters needs to be configured in Fiori System
<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/X281988/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/X281988/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">
<!--[if !mso]>
<style>
v\:* {behavior:url(#default#VML);}
o\:* {behavior:url(#default#VML);}
x\:* {behavior:url(#default#VML);}
.shape {behavior:url(#default#VML);}
</style>
<![endif]-->
<style>
<!--table
	{mso-displayed-decimal-separator:"\.";
	mso-displayed-thousand-separator:"\,";}
@page
	{margin:.75in .7in .75in .7in;
	mso-header-margin:.3in;
	mso-footer-margin:.3in;}
tr
	{mso-height-source:auto;}
col
	{mso-width-source:auto;}
br
	{mso-data-placement:same-cell;}
td
	{padding:0px;
	mso-ignore:padding;
	color:black;
	font-size:12.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:Calibri, sans-serif;
	mso-font-charset:0;
	mso-number-format:General;
	text-align:general;
	vertical-align:bottom;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	mso-protection:locked visible;
	white-space:nowrap;
	mso-rotate:0;}
.xl65
	{white-space:normal;}
.xl66
	{border:.5pt solid windowtext;}
.xl67
	{border:.5pt solid windowtext;
	white-space:normal;}
.xl68
	{font-weight:700;
	text-align:center;
	border:.5pt solid windowtext;
	background:#BFBFBF;
	mso-pattern:black none;}
.xl69
	{font-weight:700;
	text-align:center;
	border:.5pt solid windowtext;
	background:#BFBFBF;
	mso-pattern:black none;
	white-space:normal;}
.xl70
	{color:#3C3C3C;
	font-size:11.0pt;
	font-family:Arial, sans-serif;
	mso-font-charset:0;
	text-align:left;
	vertical-align:top;
	border:.5pt solid windowtext;
	background:white;
	mso-pattern:black none;
	white-space:normal;}
.xl71
	{color:#3C3C3C;
	font-size:11.0pt;
	font-family:Arial, sans-serif;
	mso-font-charset:0;
	border:.5pt solid windowtext;}
.xl72
	{font-weight:700;
	text-align:center;
	border-top:none;
	border-right:.5pt solid windowtext;
	border-bottom:none;
	border-left:.5pt solid windowtext;
	background:#BFBFBF;
	mso-pattern:black none;
	white-space:normal;}
-->
</style>
</head>

<body link="#0563C1" vlink="#954F72">



Parameter   Name | Dynamic Parameter | Default   Value | Required Value | Description | After change
-- | -- | -- | -- | -- | --
login/create_sso2_ticket | Yes | 3 | 2 | Permit   generation of SSO tickets     Parameter Description     You can use Single Sign-On (SSO) tickets to allow SSO between SAP systems,   and even beyond to non-SAP systems. An SSO ticket can be a logon ticket or an   assertion ticket. The logon ticket is transferred as a cookie with the name   MYSAPSSO2. The assertion ticket is transferred as an HTTP header variable   with the name MYSAPSSO2. Note that this requires additional configuration   steps for the issuing and accepting systems.          The issuing system should permit the generation of an SSO ticket     •login/create_sso2_ticket = 1 : SSO ticket including certificate     •login/create_sso2_ticket = 2 : SSO ticket without certificate     •login/create_sso2_ticket = 3 : Generate only assertion tickets          The SSO tickets are significantly smaller without the certificate.     Who is permitted to make changes?     Customer     Are other parameters affected or dependent?     • login/ticket_expiration_time     • login/ticket_only_by_https     • login/ticket_only_to_host          These parameters affect only logon tickets.     They do not affect assertion tickets.     Values allowed |   |   |   |   |   |  
 
  |   |  
 
login/accept_sso2_ticket | Yes | 1 | 1 |  
login/ticketcache_entries_max | No | 1000 | 1000 |   |  
login/ticketcache_off | No | 0 | 0 |   |  
login/ticket_only_by_https | Yes | 0 | 0 |   |  
icf/set_HTTPonly_flag_on_cookies | Yes | 3 | 3 |   |  
icf/user_recheck | Yes | 0 | 0 |   |  
http/security_session_timeout | Yes | 1800 | 1800 |   |  
http/security_context_cache_size | No | 2500 | 2500 |   |  
rdisp/plugin_auto_logout | Yes | 1800 | 1800 |   |  
rdisp/autothtime | Yes | 60 | 60 |   |  
  |   |   |   |   |  



</body>

</html>



![image](https://user-images.githubusercontent.com/12990241/196456416-c5623e82-a28b-4467-ae01-fdd2e95332e1.png)

## Below two SICF services needs to be activated, if already not active
 **Common Domain Cookie external service**
 **SAML 2.0 End Point**

![image](https://user-images.githubusercontent.com/12990241/196275059-723b5d8b-f399-43da-9c72-2dbf93d81182.png)

## Configuring SAML on SAP Fiori
