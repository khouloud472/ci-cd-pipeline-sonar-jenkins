FROM jenkins/jenkins:lts

USER root

# Installer JDK 17 et Maven
RUN apt-get update && apt-get install -y maven openjdk-17-jdk curl unzip git \
    && rm -rf /var/lib/apt/lists/*

# Installer SonarScanner
RUN curl -sSLo sonar-scanner.zip https://binaries.sonarsource.com/Distribution/sonar-scanner-cli/sonar-scanner-cli-4.8.0.2856-linux.zip \
    && unzip sonar-scanner.zip -d /opt \
    && mv /opt/sonar-scanner-* /opt/sonar-scanner \
    && rm sonar-scanner.zip

ENV PATH=$PATH:/opt/sonar-scanner/bin

USER jenkins
