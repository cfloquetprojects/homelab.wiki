### Introduction:
 - Large organizations strive to adopt a centralized authentication system (usually in the form of Active Directory (AD)) to promote better access control, logging, and cut down on password fatigue. 
 - While there are a plethora of different authentication options that Splunk offers, we will strictly be covering the integration of Splunk Enterprise authentication with Microsoft AD using LDAPs. 
 - This will involve the use of TLS certificates from both our `Root` and `Subordinate` certificate authorities, the configuration and deployment of which has been covered in previous guides and will not be included in todays' lab. 

### Resources:
 - Splunk Docs: [Configure LDAP with Splunk Web](https://docs.splunk.com/Documentation/SplunkCloud/latest/Security/ConfigureLDAPwithSplunkWeb)
 - Hurricane Labs: [The Practical User’s Guide for Setting up LDAP in Splunk](https://hurricanelabs.com/splunk-tutorials/the-practical-users-guide-for-setting-up-ldap-in-splunk/)
 - Splunk Conf 2015: [Best Practices for Splunk SSL](https://paperzz.com/doc/8566650/best-practices-for-splunk-ssl)

### Pre-Flight Check:

