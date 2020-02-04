IP6 link addresses cause issues resolving a usable address to some clients, so disable IPv4 by editing /boot/cmdline.txt and adding the following at the end of the line:

```
ipv6.disable=1
```

Install the JDK:

```
apt update
apt upgrade
apt install openjdk-8-jdk-headless
```

Add a application.properties file next to the sidecar jar, containing the following:

```
server.port=8080
cims.server.url=http://<host>:<port>/
app.download.username=<username>
app.download.password=<password>
```

Start the service:

```
java -jar cims-sidecar-1.4-SNAPSHOT.jar
```

Publish the service using a static avahi file /etc/avahi/services/sidecar.service:

```
<service-group>

  <name replace-wildcards="yes">sidecar on %h</name>

  <service>
    <type>_cimssc._tcp</type>
    <port>8080</port>
  </service>

</service-group>
```