Run this commands on a proxy node:

* Stats

```bash
swift -A http://$PROXY_IP:8080/auth/v1.0 -U system:root -K testpass stat
```

* Upload container

```bash
swift -A http://$PROXY_IP:8080/auth/v1.0 -U system:root -K testpass post CONTAINERNAME
```

* Create and upload a file

```bash
fallocate -l 100M FILENAME
swift -A http://$PROXY_IP:8080/auth/v1.0 -U system:root -K testpass upload CONTAINERNAME FILENAME 
```

* Download file

```bash
swift -A http://$PROXY_IP:8080/auth/v1.0 -U system:root -K testpass download CONTAINERNAME FILENAME 
```

***

* Troubleshooting:

If you encounter problems, swift logs events in `/var/log/syslog`:

```bash
cat /var/log/syslog | tail -n 50 #view last 50 lines
```