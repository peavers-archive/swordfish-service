FROM java:8-jre
MAINTAINER Chris Turner <***REDACTED-EMAIL***>

ADD ./build/libs/node-service-1.0.jar /app/
ADD docker-startup.sh /tmp/docker-startup.sh

CMD ["/bin/bash", "/tmp/docker-startup.sh"]

EXPOSE 9090