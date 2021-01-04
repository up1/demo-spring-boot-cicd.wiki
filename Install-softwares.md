## SonarQube server
```
$docker container run -d -p 9000:9000 sonarqube:7.9.5-community
$docker container ps
```

Access to `server:9000`

* user=admin
* password=admin

## Artifactory server with [Nexus repository](https://www.sonatype.com/nexus/repository-oss)
```
$docker container run -d -p 8081:8081 --name nexus sonatype/nexus3
$docker container ps
```

Access to `server:8081`

* user=admin
* password=password