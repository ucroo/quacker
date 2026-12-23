FROM jetty:11.0.20-jdk17-alpine-amazoncorretto
USER root
RUN apk add --no-cache iputils
RUN cd /; mkdir otelJars
# Fixed names, because provisioning passes the same -javaagent path whichever image a quacker runs, and a JVM whose
# agent path is missing does not start. Upgrade by changing the source file, never the destination.
COPY extraJars/opentelemetry-javaagent-2.34.0.jar /otelJars/opentelemetry-javaagent.jar
COPY extraJars/exporter-auto-0.37.0-alpha-shaded.jar /otelJars/exporter-auto-shaded.jar
RUN cd /; chown -R jetty:jetty otelJars
USER jetty
EXPOSE 8080
ENV JAVA_OPTIONS="--add-opens=java.base/java.net=ALL-UNNAMED --add-opens=java.base/java.lang.invoke=ALL-UNNAMED --add-opens=java.base/java.lang=ALL-UNNAMED --add-opens=java.base/java.util=ALL-UNNAMED"
COPY server.ini /var/lib/jetty/start.d/server.ini
COPY *.war /var/lib/jetty/webapps/root.war