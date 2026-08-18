FROM openjdk:17.0.2-jdk
EXPOSE 8091
ADD target/docker-aug.jar docker-aug.jar
ENTRYPOINT [ "java","-jar","docker-aug.jar"]