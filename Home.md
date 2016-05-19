After a few months of hard work, I'm proud to announce that **NethServer 7 alpha3 has been released** and is publicly available.

Alpha3 is another big step forward towards the **Active Directory integration and a centralized account management** (so-called "multi-site") 

We’re thrilled to share it with you and hear your feedback. We’ve got a lot of news to share with you, so let’s jump right into it.

## Overview

NethServer is now designed to **leverage existing Microsoft AD infrastructure and simplify administrative and user control**. Administrators can quickly and securely roll out policy decisions using their existing Active Directory. Users authenticate against a single directory, removing the need for multiple accounts, syncing passwords or duplicating information.


## Account management
Account management is now part of the core, so after the installation different scenarios are supported:

* on the local machine running OpenLDAP or Samba Active Directory
* on a remote NethServer running OpenLDAP or on a remote Active Directory (Samba or Windows)

## Samba4 technology
Integrating Samba4 technologies, **NethServer is able to become an Active Directory Controller** itself, joining a Windows Server, LDAP server or any Samba4-based controller, like another NethServer as well.

Benefits from Samba4 technology

* different NethServer installations can now share users and groups
* it's available an advanced domain management through the RSAT tools

## Differences from NethServer 6.x

On NethServer 6, we joined to an Active Directory domain in Samba ADS mode, Therefore some limitations come up:

* only some services are configured to work with it
* the web UI does not show AD accounts at all. 

The underlying architecture suffers of years of adjustments and there are 3 user databases to keep aligned. The old implementation and the configuration was very complex, at least 4K lines of code.

## Big mailserver enhancements
Mail server received a lot of love from our developers:

* all users automatically have a valid mail address: username@domain (of course, you can disable it)
* mail alias page has been refactored and now you can create distribution lists with internal and external mail addresses
* you can now create shared mailboxes and associate them to a custom mail alias
* mail quota and mail queue status have been moved under the Status menu section

## Under the Hood
We have focused on one main aspect: **replace the current user management layer with SSSD**.

What does it mean? It means that we are trying to **create a flexible system which can support authentication and authorization on both OpenLDAP and AD** (as Samba 4 or even a real Windows machine).

As you can imagine, this is a huge change at many levels, from e-smith layer to web interface.

## Supported and unsupported modules

Much work have been done under the hood and many modules must be adapted to the new core.
This release brings a limited number of supported modules, we will work hardly in the next days to add all missing ones.

### Supported modules:
* IPS (Snort)
* Backup
* DNS and DHCP
* Hylafax
* Firewall
* FTP
* Printers
* UPS
* Bandwidth monitor (ntopng)
* HTTPD
* OpenVPN
Collectd with CGP
* MariaDB (MySQL)
* PostgreSQL
* SNMP
* 

### Temporary unsupported modules:

* Shared folder, including Samba and HTTP shares (a full refactor is needed)
* Webtop 4
* Roundecubemail (should work without phonebook)
* Chat
* Web proxy and web content filter
* VPN IPSec (tunnels alreay work)
* Owncloud (need testing with AD and OpenLDAP)
* Pop3 proxy
* Adagios and OCS inventory

Following supported modules have been moved inside the NethForge
SOGo
WebVirtMgr (KVM)

Deprecated modules:

Fax web client (Faxweb2)
Collectd web, replaced by CGP



## Download and Test

We need your help to **make NethServer 7 the best release yet**, so please take some time to download and try out the Alpha and make sure the things that are important to you are working. Upgrade from Alpha 2 is NOT supported!

If you find a bug, please report it – every bug you uncover is a chance to improve the experience for thousands of NethServer users worldwide.

Together, **we can make NethServer rock-solid**. We have a culture of coordinating new features and pushing fixes upstream as much as possible, and your feedback will help improve not only NethServer but Linux and free software as a whole.

Ready to check it out? Then head to the docs and download


