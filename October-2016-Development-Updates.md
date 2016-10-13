As you know a lot of work has been done since the release of beta2 not only much testing and bug fixing on Samba 4!
**So it is time to go and catch up to our development report!**

## Deep packet inspection
The biggest items during this period include the **deep packet inspection to the firewall using NDPI** 
[This feature](https://github.com/NethServer/dev/issues/5102) will allow the administrator to create firewall rules like "only the boss computer can access Facebook" or "nobody can use torrent"

<img src="/uploads/db8506/original/2X/b/bf4ff1c41ab0fd0af3fa159ee02181963f09225f.png" width="563" height="119">

## New time conditions on firewall rules
The firewall now supports conditions based on times. Administrators should be able to create rules like this:

* Block Facebook during working hours in the working days
* Allow Facebook only during the lunch time

<img src="/uploads/db8506/original/2X/4/4233a5ab96796a21ac0c5b05b77b11ace0be9c01.png" width="550" height="160">

##New interface for the Traffic shaping 
A better implementation of traffic shaping with a brand new interface **allows the creation of complex rules** also with nDPI support. 
For example, **during the office hours facebook traffic has low priority**

The "Firewall rules" page are expanded adding the "low priority" and "high priority" actions on rule creation, and Bandwidth configuration of red network interface has been moved inside the "Network" page removing  the "Traffic shaping" panel.

<img src="/uploads/db8506/original/2X/e/e6febc06b358c7f87910d3c276c00ae87cb36955.png" width="559" height="192">

## Suricata new IPS software
We have replaced Snort with Suricata and testing [a new web interface](http://wiki.nethserver.org/doku.php?id=userguide:web_interface_for_suricata) (Thanks @jackyes for the contribution) 

##New web interface to restore data from old backups
In the past, files to restore shown in interface are only from the last backup.
Now, user is able to select from which backup files should be restored and see from interface files that are from the selected backup.

## Improved full text search for IMAP
The upstream dovecot package provides the Lucene-based FTS (Full Text Search) plugin, we have enabled it by default on ns7, so the speed of searches by IMAP client and webmail is now vastly improved.


> Our amazing @dev_team and  @quality_team have outdone itself this time!

