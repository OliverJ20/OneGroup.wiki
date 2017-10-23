## Table of Contents

- **[Introduction](#introduction)**
- **[OpenVPN Config](#openvpn-config)**
- **[CherryPy Config](#cherrypy-config)**
    - [SSL](#ssl-config)
- **[Mail Config](#mail-config)**
- **[Multinode Config](#multinode-config)**



## Introduction
OneGroup has a wide range of configuration options to suit the needs of system administrators. On startup, OneGroup looks for configurations files in the following locations (in order):

    1. /etc/onegroup/onegroup.conf               
    2. /usr/local/onegroup/onegroup.conf 
    3. current directory

If no configuration is found, the default values are used. This will likely cause your system operate in undocumented conditions. It is recommended to specify your configuration in `/etc/onegroup/onegroup.conf` to prevent undocumented behavior.

## OpenVPN Config
This section covers the OpenVPN configuration. This is mainly so OneGroup knows where to look for files to perform management tasks. These settings are import for OneGroup to be able perform user and group management tasks.


`openvpn_keys` is the directory where the client's key/certificate pairs are stored. OneGroup will create a sub directory each time a new key/pair is created for easy access. This setting is important to allow OneGroup to manage users and distribute key/certificate pairs. The default setting is `/etc/openvpn/keys`.


`openvpn_ersa` is the directory containing all the easy-rsa scripts. OneGroup uses this setting when creating and revoking client key/certificate pairs. Without this setting OneGroup cannot perform any user management tasks. The default setting is `/etc/openvpn/easy-rsa`.

`openvpn_server_config` and `openvpn_client_config` are the locations of the OpenVPN server and client configuration files respectively. OneGroup uses the server config to add routes for group management. Routes are added in a very strict manner to prevent breaking the existing configuration. OneGroup uses the client config the base for creating individual config files for clients. OneGroup assumes that key/certificate pairs are distributed as a single .ovpn file, and that the server's ca certificate is already integrated into the client config. Without these settings OneGroup cannot perform any user or group management tasks. The default setting for the server configurations is `/etc/openvpn/server.conf` and `/etc/openvpn/client.conf` for the client configuration. 

`openvpn_ccd` is the location of the OpenVPN client configuration directory. OneGroup uses this setting to specify which group a user belongs to. Without this setting OneGroup cannot perform any group management tasks. The default setting is `/etc/openvpn/ccd`.


## CherryPy Config
This section covers the CherryPy server configuration. Theses settings dictate how users interact with OneGroup. For most users the default settings will work fine. More advanced may want to change these settings to suit their needs, such as using a non standard port or enable SSL.

`secret` is the secret seed flask uses for session cookies. Changing this setting is **not recommended** for security reasons. 'RANDOM' ensures that OneGroup generates a secure seed on startup. See [security](https://github.com/OliverJ20/OneGroup/wiki/Security) for more details on how OneGroup generates a secure seed. If you do decide to set your own secret seed replace `RANDOM` with your desired seed. The default setting is `RANDOM` (Securely generated seed generated on startup).

`delete_on_expire` is used to determine if a client's user entry should be deleted when their keys expire (see [usage](https://github.com/OliverJ20/OneGroup/wiki/Usage) for more information on expiring key/certificate pairs). If set to `True` the user will be completely deleted from the system when their key/certificate pair expire. If set to `False`, the client's keys are revoked but they remain on the system. The default setting is 'False`.

`server_port` and `server_host` are the port number and ip address that OneGroup will be available from. In most cases the default values will be sufficient. Note that if you wish to use SSL, there is no need to change `server_port` (see [SSL](#ssl-config) for more details. The default settings are: `80` for `server_port` and `0.0.0.0` for `server_host`.

#### SSL Config 
`server_ssl_cert`, `server_ssl_private`, and `server_ssl_cert_chain` specify the OneGroup SSL settings. `server_ssl_cert` and `server_ssl_private` refer to the server's certificate and private key respectively. `server_ssl_cert_chain` is for specifying the certificate authorities of the certificate and private key. This field is optional for self signed certificates. Note that if `server_ssl_cert` and `server_ssl_private` are set, OneGroup automatically operates on port 443. This overrides the `server_port` setting. 

To not use ssl; set the above fields (`server_ssl_cert`, `server_ssl_private`, and `server_ssl_cert_chain`) to `None`. To use a self signed certificate; set only `server_ssl_cert_chain` to `None`. The default setting is no ssl (`server_ssl_cert`, `server_ssl_private`, and `server_ssl_cert_chain` are `None`).



## Mail Config
This section covers the settings required to use the email functionality. All these fields are required to use the email functionality, which is used for resetting forgotten passwords and key distribution (see [usage](https://github.com/OliverJ20/OneGroup/wiki/Usage) for more information).

`email` and `password` are the email address and password OneGroup should use with it's email functionality. Using fake values will prevent OneGroup from sending emails. If you wish to disable the email features, leave these fields as their default values. The default settings are `email@domain.com` for `email` and `password` for `password`.

`mail_server` and `mail_port` are the STMP server's address and port for the email address set in `email`. It is important that these are set to the correct domain for `email`. The default settings are `smtp.gmail.com` for `mail_server` and `465` for `mail_port` (Gmail's STMP servers. No changes required to work with gmail).


## Multinode Config
This section covers the settings required to use the multinode feature. More information on how multinode works can be found on the [multinode](https://github.com/OliverJ20/OneGroup/wiki/Multinode) page. It is important that these settings are set correctly. If incorrectly set, OneGroup will assume the singlenode operational mode. 
 
`multinode` specifies if OneGroup should operate in singlenode or multinode operational mode. By default, multinode is disabled. This setting must be set to `True` for OneGroup to assume the multinode operational mode. If set to `False`, the following settings will be ignored. The default setting is `False`. 

`node` specifies if this instance of OneGroup should operate as a master or a slave node. More information on the differences between master and slave nodes can be found [here](https://github.com/OliverJ20/OneGroup/wiki/Multinode). The default setting is `master`.

`node_ssl_verify` specifies if OneGroup should verify SSL Certificates when making requests to other nodes. This option is used by the master only as slave nodes do not make requests. There is no reason to change this setting if you're not using HTTPS for internode communication. Disabling verification has **serious security implications**. You should only do so if you are using self-signed certificates for HTTPS. The default setting is `True`.

`node_locations` specifies the names and addresses of the slave nodes controlled by the master. Note that this setting is ignored on slave nodes, as they are only required to communicate with a master node. Slave nodes must be defined between the `node_locations={` and `}`. Each slave should have their own line and be specified using the following format:

`nodeName nodeAddress[:nodePort]`

For example here is a 3 node system. 2 Slave nodes and a Master node

```
node_locations={
slave1 192.168.1.1
slave2 192.168.1.2:8080
}
```
Node names can also be anything as long as it doesn't contain spaces. Node address can be IP Addresses or domain names. Node port is optional. If no port is specified, it is assumed that port 80 is being used. **DO NOT SPECIFY HTTP OR HTTPS IN THE NODE ADDRESS!** HTTP is automatically added by OneGroup. To specify HTTPS communication, set the optional port to be 443.

To specify that the master node can also act a slave, the `self` keyword is used for the node address. Using the previous example and adding the master node we get the following:

```
node_locations={
master self
slave1 192.168.1.1
slave2 192.168.1.2:8080
}
```

A port **cannot** be set for a master node acting as a slave, as any command issued by a master to itself is treated as a singlenode operation (see [multinode](https://github.com/OliverJ20/OneGroup/wiki/Multinode)). 

The default setting for `node_location` is as follows:

```
node_locations={
master self
}
```