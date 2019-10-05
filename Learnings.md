Welcome to the Docker wiki!

FROM tomcat:8
ADD https://qt-s3-new-testing.s3.us-west-2.amazonaws.com/spring-petclinic.jar spc.jar
LABEL AUTHOR="Raju"
ENTRYPOINT ["java", "-jar"]
CMD ["spc.jar"]

$ docker stats 7e05a798a6ae

$ docker exec -it 7e05a798a6ae /bin/bash

$ docker inspect 7e05a798a6ae | grep -i vol