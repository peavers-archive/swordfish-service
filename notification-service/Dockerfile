FROM java:8-jre
MAINTAINER Chris Turner <***REDACTED-EMAIL***>

ADD ./build/libs/notification-service-1.0.jar /app/
CMD ["java", "-Xmx200m", "-jar", "/app/notification-service-1.0.jar"]