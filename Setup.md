Steps:

To enable gzip compression in Tomcat Server:

```xml
<Connector compressableMimeType="text/html,text/xml,application/xml,text/javascript,text/css,text/plain,application/x-javascript,application/json" compression="on" compressionMinSize="2048" connectionTimeout="20000" noCompressionUserAgents="gozilla, traviata" port="8080" protocol="HTTP/1.1" redirectPort="8443"/>
```

To Start fuseki Server:

```
./fuseki-server --update --loc="/Users/yogeshpandey/Documents/safetyCheck/SafetyCheck/data/tdb" /sc
```

```
fuseki-server.bat --update --loc="C:\Git\SafetyCheck\data\tdb" /sc
```

Use ngrok in environment where :80 port is not available 
```
./ngrok http 8181
```
