# 🚀 Demo project to show the demo of GraalVM 🚀

Find the Docker image in DockerHub at - https://hub.docker.com/repository/docker/sheikhsuhail/accounts/general (tag: 
graalVM)

## Important Links
- GraalVM Website - https://www.graalvm.org/
- GraalVM Reachability metadata - https://github.com/oracle/graalvm-reachability-metadata
- SDKMAN - https://sdkman.io/
- Spring Start - https://start.spring.io/

## Commands used in the video

|     Maven Command       |     Description          |
| ------------- | ------------- |
| "export MAVEN_OPTS="-Xmx6000m"" | To assign more memory to maven |
| "mvn clean -Pnative native:compile" | To compile and generate a native code of SpringBoot app |
| "mvn spring-boot:build-image" | To generate a docker image using Buildpacks. No need of Dockerfile |
| "docker images" | To see the list of docker images |
| "docker run  -p 8080:8080 eazybytes/accounts:normal" | To start a docker container based on a given image |

