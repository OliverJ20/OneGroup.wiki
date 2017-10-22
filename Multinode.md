**NOTE:** Please read the [security](https://github.com/OliverJ20/OneGroup/wiki/Security#multinode) section on multinode to ensure you're aware of the possible security issues around a multinode deployment.

## Table of Contents

- **[Introduction](#introduction)**
- **[Terminology](#terminology)**
- **[Architecture](#architecture)**
- **[Setup](#setup)**
- **[User Management](#user-management)**
    - [Users](#users)
    - [Groups](#groups)


### Introduction

Multinode allows administrators to manage multiple OpenVPN instances from one interface. Multinode can allows you perform all the tasks you could on a normal OneGroup deployment over multiple instances as if they were all on the same system. There is no limit to how many OpenVPN instances that can be managed from a single OneGroup interface, meaning a multinode system is perfect for large scale systems. 


### Terminology

The following terminology will be used to describe multinode throughout the rest of this guide.

**Node**: a single machine running an instance of OneGroup. Usually accompanied by an OpenVPN server on the same machine.

**Slave node**: a node which has no web interface and interacts only with a master node

**Master node**: a node which is incharge of managing the slave nodes. Master nodes have a web interface which administrators use

**Multinode**: a group of nodes operating together. Contains one master node and at least one slave node 

**Singlenode**: a term used to describe a normal OneGroup setup (e.g. a standard OneGroup install with multinode disabled).

### Architecture

A multinode system contains a single master node and at least one slave node. Each node has it's own instance of OneGroup running on it. Nodes communicate with each other via HTTP (or HTTPS if enabled). Only a master node knows the location of the other nodes. The locations of the slave nodes are passed to the master node via their configuration file (see [configuration](https://github.com/OliverJ20/OneGroup/wiki/Configuration#multinode-config) for details). When an action is made on the master node, OneGroup will automatically determine which node the action needs to be performed on.

The master node contains a master database of all user and group information across all nodes. This means that slave nodes are naive to their own user an group populations. Each individual node maintains their own firewall rules to allow for node specific rules if required. 

It is possible for a master node to also act as a slave node. This would be reminiscent of how a singlenode system would operate. This means you could essentially 2 slave nodes without having an extra node to be the master. When a master node issues commands to itself, it acts as if it was a singlenode instance. 

### Setup

Setting up a multinode system is as simple as installing OneGroup on all nodes in the system. Once installed, each node will need to be configured as either a master or a slave node. For slave nodes, this is as simple as setting `multinode` to `True` and `node` to `slave`. On a master node, the following steps are required:

```
1. Set multinode to True
2. Set node to master
3. List all the slave nodes in node_locations
```

Once the configuration has been applied, actions that are node specific will either allow administrators to select a node or display the node an action will be carried out on. See [configuration](https://github.com/OliverJ20/OneGroup/wiki/Configuration#multinode-config) for more details applying the multinode configuration. 


### User Management

In a multinode system, there are some rules as to how users and groups are managed. 

#### Users

A user can only belong to one node and cannot be moved. Moving of clients between nodes would require new keys been generated on the new node, which would provide a interruption to the client's user experience. A user can be assigned and moved between groups on their node without issue.

For passphrase and email clients, only the master node is required to have email credentials to perform email functions. Further more, passphrase clients will only login to the master node. All handling of clients will be done through the master node for simplicity.

#### Groups

A group must belong to a single node. This for simplicity, as coordination of OpenVPN client configurations and firewall rules over multiple nodes is unreasonable and redundant to a certain degree. It is also impossible to move a group between nodes for the same reason. Users can only belong to a group of the same node for the same reason. There is no limit to how many groups you can have on a single node (except for ip address space).  
