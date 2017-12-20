FROM java:8-jre
MAINTAINER Chris Turner <***REDACTED-EMAIL***>

ADD ./build/libs/edge-service-1.0.jar /app/

CMD ["curl", "-o", "/tmp/key.p12", "${CERT_LOCATION}", "&&", "java", "-Xmx200m", "-jar", "/app/edge-service-1.0.jar"]

EXPOSE 8443