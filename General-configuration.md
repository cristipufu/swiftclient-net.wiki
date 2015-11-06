## General configuration

In this tutorial I will guide you through the creation of a storage cluster using the ___OpenStack Swift___ services.
Before starting this guide, you need to have at least one functional machine (vm or whatever) that represents a proxy/storage node or both, with ___Ubuntu 14.04___ installed.

***

Firstly, we are going to setup some basic stuff on all nodes (proxy and storage nodes). Run commands as ___root___ user.

* Create a user (in this example username=___swift___, password=___swiftpass___) which Swift services/daemons will run under:

```bash
useradd --create-home --user-group --shell /bin/bash swift
```
```bash
echo swift:swiftpass | chpasswd
```

***

* Install prerequisites:

```bash
apt-get install python-software-properties swift python-swiftclient openssh-server
```

***

* Create swift ___config directory___ and change the ownership:

```bash
mkdir /etc/swift && chown -R swift:swift /etc/swift
```

***

* Create swift ___config file___ and copy it to all other nodes. Remember that you must use the same hash prefix/suffix for all current and future nodes. The hash is used as a salt when hashing to determine mappings in the ring.

```bash
cat >/etc/swift/swift.conf <<EOF
[swift-hash]
#random unique strings that can never change (DO NOT LOSE)
swift_hash_path_prefix = od -t x8 -N 8 -A n </dev/random
swift_hash_path_suffix = od -t x8 -N 8 -A n </dev/random
EOF
```

```bash
scp <ip_address_node_where_config_resides>:/etc/swift/swift.conf /etc/swift/

```
***

* Create swift ___runtime directory___:

```bash
mkdir -p /var/run/swift && chown -R swift:swift /var/run/swift
```

The `/var/run/` directory is `tmpfs` so it is gone at system shutdown. In order to recreate it at startup you have to edit the `/etc/rc.local` and add the previous commands:

```bash
sed '/^exit 0/i\mkdir -p /var/run/swift && chown -R swift:swift /var/run/swift' /etc/rc.local
```

***

After you've finished with the previous steps on all nodes, continue with the following tutorials depending on the node's role starting with the proxy nodes:

[Proxy node configuration](https://github.com/vtfuture/SwiftClient/wiki/Proxy-node-configuration)

[Storage node configuration](https://github.com/vtfuture/SwiftClient/wiki/Storage-node-configuration)