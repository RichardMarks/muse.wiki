
### Using sonarqube [https://www.sonarqube.org/](https://www.sonarqube.org/) with Docker

#### Prerequisites

- Install Docker Desktop
- Configure Docker Engine to use at least 8GB of RAM.


```
docker pull sonarqube

docker run -d --name sonarqube -e SONAR_ES_BOOTSTRAP_CHECKS_DISABLE=true -p 9000:9000 sonarqube:latest

docker network create sqhost

docker network connect sqhost sonarqube

open http://localhost:9000

GUI: create project, generate TOKEN

docker pull sonarsource/sonar-scanner-cli

docker run \
    --network=sqhost \
    --rm \
    -e SONAR_HOST_URL="http://localhost:9000" \
    -e SONAR_LOGIN="TOKEN" \
    -v ".:/usr/src" \
    sonarsource/sonar-scanner-cli

```
