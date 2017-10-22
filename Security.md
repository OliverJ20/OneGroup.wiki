## Table of Contents

- **[Introduction](#introduction)**
- **[Access Control](#access-control)**
    - [Secret Key Creation](#secret-key-creation)
- **[User Types and Management](#user-types-and-management)**
- **[Key Management](#key-management)**
- **[Multinode](#multinode)**



### Introduction
This document describes the state of security for OneGroup. It should be assumed that this page is accurate at time of reading and should be updated as development progresses. Any known security issues can be found here under the relevant sections. This should be required reading for any system administrator using OneGroup.

### Access Control
Onegroup's functions are accessed via the web interface and are secured with username and password authentication. Passwords are stored in the database as a SHA256 Hash using `passlib`. An account's email address is required to reset a forgotten password. 

Client users of the passphrase authentication type have access to a client page where they can download their client config (which contains their client key and certificate). They can do so only once. If they require new keys, they can request them from this page also. New keys are granted only on admin approval.

Admin users have access to the main administrator dashboard. From here they can manager users, groups, firewall rules and view logs. More information can be found in [usage](https://github.com/OliverJ20/OneGroup/wiki/Usage).

Access to these areas is enforced through the use of sessions. While these sessions are server side and cryptographically signed, they are not hidden from a used. They cannot be edited, but they can be viewed. More information on how flask handles sessions can be found [here](http://flask.pocoo.org/docs/0.12/quickstart/#sessions).

#### Secret Key Creation

To cryptographically sign sessions, flask requires a secret key. OneGroup generates this key by default. System administrators can elect to choose their own key, but this is **not advised unless they know what they are doing**. OneGroup generates a 288-bit long key using python's `os.urandom` function. `os.urandom` uses OS-Specific randomness. For linux machines this is `/dev/urandom/`. More information on `os.urandom` can be found [here](https://docs.python.org/3.4/library/os.html#miscellaneous-functions). 

### User Types and Management

OneGroup has 3 different user authentication schemes: Passphrase, Email, and None. Each scheme has it's own level of access and information requirements.

_Passphrase_ users can login to OneGroup using a username and password. Administrator accounts always use passphrase authentication. When a user is created with passphrase authentication, a random password is generated and emailed to the given email address. Passphrase clients gain access to the client page where they can download their keys (only once) and can request new keys if they lose their keys. 

Client's can change their password through their client page. If a user forgets their password, they can request a new password link be sent to their email via the forgotten password link on the login page.

_Email_ users cannot login to OneGroup and have their client configuration sent to them via their specified email. This authentication type is added for greater admin control while still allowing OneGroup to handle the key distribution. Note that if the user loses their keys, it is their responsibility to contact the admin. OneGroup currently doesn't have the support for such actions (although this could change in the future).

_None_ users cannot login to OneGroup and do not provide an email address. This authentication type exists to allow admins full control over how keys are distributed. As with email, it is the client's responsibility to contact the admin if they lose their keys. The security of this type depends on how the administrator decides to distribute keys.

### Key Management

OneGroup stores the client's entire key/certificate pair in the OpenVPN key folder. A copy of the client's configuration (and therefore their client key and certificate pair) is stored in `/usr/local/onegroup/keys/` for easy access by OneGroup. **This is inherently insecure.** Extra effort by system administrators should be taken to secure the machine the 
OneGroup machine to limit the risk. 

This isn't aided by the fact that there is no option to run OneGroup with non root privileges. It would not take much editing of the source and additional filesystem permissions to do however. All that would need to be done is to [run the service as a non root user](https://www.freedesktop.org/software/systemd/man/systemd.exec.html) and set read and write access to `/usr/local/onegroup/` and to the OpenVPN directories specified in the [configuration](https://github.com/OliverJ20/OneGroup/wiki/Configuration#openvpn-config). 

### Multinode

There are a few security concerns with running a multinode setup. The first being communication between nodes. As of the current state of OneGroup **There is no authentication between master and slave nodes.** It is suggested that extra caution should be taken when setting up the firewall in a deployment environment to limit unauthorized access to slave nodes. Clients only interact with OneGroup via the master node, so a simple solution is to only allow requests originating from the master node to reach slave nodes on their open OneGroup port. 

It is possible and recommended to use SSL for internode communication. All that is required is to setup SSL on each node and instruct the master to make requests to slave nodes on port 443. More information on how to do this can be found in [configuration](https://github.com/OliverJ20/OneGroup/wiki/Configuration)

The second issue involves key management, where master nodes will have the client configs of all users on the system in `/usr/local/onegroup`. This includes all clients on slave nodes. This means if an attacker was to gain shell access to the master node, they would have all keys for every client across all nodes. This is an implementation problem. See [key management](#key-management) for mitigation strategies. 