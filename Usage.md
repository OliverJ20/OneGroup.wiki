# Usage
## By Category
### General Server Status
**Page: Home -**
 OneGroup allows for a system administrator to monitor the current active traffic within their network, including the Network and Routing activity for each client.
 
The type of Network Activity status of each client that a system administrator can monitor includes; 
* Name 
* Address 
* Bytes Received
* Bytes Sent
* Connection Time

The type of Routing Activity status of each client that a system administrator can monitor includes; 
* Name 
* Virtual Address 
* Real Address 
* Last Reference

A system administrator is also able to preview the last 10 recorded activities in the log from within the Home page.

**Multinode Features-**
If an administrator is within a multinode system, they have the option to specify from which node they would like to retrieve the aforementioned information.

### Log Status
**Page: Logs -**
 OneGroup allows for a system administrator to access a history of activity for their server in chronological order. A system administrator is also able to dynamically search through the logs either by date or the recorded activity.

OneGroup also provides the functionality for a system administrator to export the activity logs, between a specified date range, as a text file.

**Multinode Features-**
Similar to the Home page, if an administrator is within a multinode system, they have the option to specify from which node they would like to retrieve their logs.

### IP Tables
**Page: Config -**
A system administrator is able to manipulate/restrict the access to certain addresses for users connected to the VPN through IP Table rules. The configuration of these rules are split into two categories; IP Table Policy Rules and IP Table Standard Rules.

From within the corresponding table, a system administrator is able to adjust existing rules as well as create new rules.

### Users Management
**Page: Users -**
 OneGroup allows for a system administrator to actively manage and create users and groups as well as handle current user requests. Adding a user will allow an administrator to grant access to the VPN in various way to the user. 

* Users.

The user information table consists of each User's;
* Name 
* Address
* Authentication Type 
* Connection Type
* Group 
* Expiry Date 

There are three types of users a system administrator can create
* Username and Password User
* Email User
* NULL User

**Username and Password User -**
  These users created by the system administrator will receive an email from the provided email address specified by the system administrator, in the email the users will be provided with a username and generated password for them to login in to the platform and access the VPN.

**Email User -**
  These users created by the system administrator will receive an email from the provided email address specified by the system administrator, however they will only receive their keys and certificates to download and no login information or account to the platform.

**NULL Users -**
  These users created by the system administrator will receive nothing, they will be added to the user page to be viewed but no email with any login information or downloadable keys will be sent.  

A system administrator is also able to edit or delete the user information, as well as download the corresponding user keys. 

* Requests.

The request information table consists of the name and request type for each request a user has made. This table also allows a system administrator to approve or decline the user request.

* Groups.

The group information table consists of the group name and the internal/external address for the group. A system administrator is also to adjust the options for each group from this table.

