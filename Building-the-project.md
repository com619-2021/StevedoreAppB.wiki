# Building the project

**If the integration team needs changes to this please contact us**

Currently a docker image can be created by running: `mvn compile com.google.cloud.tools:jib-maven-plugin:2.3.0:dockerBuild`

This docker image can then be run with: `docker run -p 8080:8080 -t stevedores`

