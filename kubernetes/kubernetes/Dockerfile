FROM tomcat:9.0
RUN rm -rf /usr/local/tomcat/webapps/*
COPY Hospital-Management-System.war /usr/local/tomcat/webapps/
EXPOSE 8080
HEALTHCHECK --interval=30s --retries=3 CMD curl -f http://localhost:8080/ || exit 1

CMD ["catalina.sh", "run"]