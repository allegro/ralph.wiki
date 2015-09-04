1. Data center visualization doesn't work - we need to fix API permissions. Workaround: None. Wait until we fix the issue. 
2. Upgrading the database from version 23 doesn't work. You should do clean install of this version.
Possible workaround: export data, upgrade ralph deb package, reininitialize database from scratch as described in installation, import the data. You can loss some data in this case.
