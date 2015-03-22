#Motivation:

generate a Makefile (for simple use-case) from apache maven. Download the required jars

recursive macro

# Stylesheet

https://github.com/lindenb/xslt-sandbox/tree/master/stylesheets/maven/pom2make.xsl

# Example:

```shell
$ xsltproc pom2make.xsl "http://central.maven.org/maven2/org/eclipse/jetty/jetty-server/9.3.0.M2/jetty-server-9.3.0.M2.pom"  2> /dev/null 
```
output:

```make
lib.dir=lib
all.jars = $(addprefix ${lib.dir}/,$(sort  org/eclipse/jetty/jetty-server/9.3.0.M2/jetty-server-9.3.0.M2.jar javax/servlet/javax.servlet-api/3.1.0/javax.servlet-api-3.1.0.jar org/eclipse/jetty/jetty-http/9.3.0.M2/jetty-http-9.3.0.M2.jar org/eclipse/jetty/jetty-util/9.3.0.M2/jetty-util-9.3.0.M2.jar javax/servlet/javax.servlet-api/3.1.0/javax.servlet-api-3.1.0.jar org/slf4j/slf4j-api/1.7.10/slf4j-api-1.7.10.jar org/eclipse/jetty/jetty-io/9.3.0.M2/jetty-io-9.3.0.M2.jar org/eclipse/jetty/jetty-util/9.3.0.M2/jetty-util-9.3.0.M2.jar javax/servlet/javax.servlet-api/3.1.0/javax.servlet-api-3.1.0.jar org/slf4j/slf4j-api/1.7.10/slf4j-api-1.7.10.jar org/eclipse/jetty/jetty-jmx/9.3.0.M2/jetty-jmx-9.3.0.M2.jar org/eclipse/jetty/jetty-util/9.3.0.M2/jetty-util-9.3.0.M2.jar javax/servlet/javax.servlet-api/3.1.0/javax.servlet-api-3.1.0.jar org/slf4j/slf4j-api/1.7.10/slf4j-api-1.7.10.jar))

.PHONY:all

all: ${all.jars}
${all.jars} : 
	mkdir -p $(dir $@) && curl -o $@ "http://central.maven.org/maven2/$(patsubst ${lib.dir}/%,%,$@)"
```

pipe in GNU make:

```
$ xsltproc pom2make.xsl "http://central.maven.org/maven2/org/eclipse/jetty/jetty-server/9.3.0.M2/jetty-server-9.3.0.M2.pom"  | make -f - 
Downloading metadata http://central.maven.org/maven2/javax/servlet/javax.servlet-api/maven-metadata.xml to get release version
Getting POM: http://central.maven.org/maven2/javax/servlet/javax.servlet-api/3.1.0/javax.servlet-api-3.1.0.pom
Getting POM: http://central.maven.org/maven2/org/eclipse/jetty/jetty-http/9.3.0.M2/jetty-http-9.3.0.M2.pom
Getting POM: http://central.maven.org/maven2/org/eclipse/jetty/jetty-util/9.3.0.M2/jetty-util-9.3.0.M2.pom
Downloading metadata http://central.maven.org/maven2/javax/servlet/javax.servlet-api/maven-metadata.xml to get release version
Getting POM: http://central.maven.org/maven2/javax/servlet/javax.servlet-api/3.1.0/javax.servlet-api-3.1.0.pom
Downloading metadata http://central.maven.org/maven2/org/slf4j/slf4j-api/maven-metadata.xml to get release version
Getting POM: http://central.maven.org/maven2/org/slf4j/slf4j-api/1.7.10/slf4j-api-1.7.10.pom
Getting POM: http://central.maven.org/maven2/org/eclipse/jetty/jetty-io/9.3.0.M2/jetty-io-9.3.0.M2.pom
Getting POM: http://central.maven.org/maven2/org/eclipse/jetty/jetty-util/9.3.0.M2/jetty-util-9.3.0.M2.pom
Downloading metadata http://central.maven.org/maven2/javax/servlet/javax.servlet-api/maven-metadata.xml to get release version
Getting POM: http://central.maven.org/maven2/javax/servlet/javax.servlet-api/3.1.0/javax.servlet-api-3.1.0.pom
Downloading metadata http://central.maven.org/maven2/org/slf4j/slf4j-api/maven-metadata.xml to get release version
Getting POM: http://central.maven.org/maven2/org/slf4j/slf4j-api/1.7.10/slf4j-api-1.7.10.pom
Getting POM: http://central.maven.org/maven2/org/eclipse/jetty/jetty-jmx/9.3.0.M2/jetty-jmx-9.3.0.M2.pom
Getting POM: http://central.maven.org/maven2/org/eclipse/jetty/jetty-util/9.3.0.M2/jetty-util-9.3.0.M2.pom
Downloading metadata http://central.maven.org/maven2/javax/servlet/javax.servlet-api/maven-metadata.xml to get release version
Getting POM: http://central.maven.org/maven2/javax/servlet/javax.servlet-api/3.1.0/javax.servlet-api-3.1.0.pom
Downloading metadata http://central.maven.org/maven2/org/slf4j/slf4j-api/maven-metadata.xml to get release version
Getting POM: http://central.maven.org/maven2/org/slf4j/slf4j-api/1.7.10/slf4j-api-1.7.10.pom
mkdir -p lib/javax/servlet/javax.servlet-api/3.1.0/ && curl -o lib/javax/servlet/javax.servlet-api/3.1.0/javax.servlet-api-3.1.0.jar "http://central.maven.org/maven2/javax/servlet/javax.servlet-api/3.1.0/javax.servlet-api-3.1.0.jar"
  % Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
                                 Dload  Upload   Total   Spent    Left  Speed
100 95806  100 95806    0     0   410k      0 --:--:-- --:--:-- --:--:--  412k
mkdir -p lib/org/eclipse/jetty/jetty-http/9.3.0.M2/ && curl -o lib/org/eclipse/jetty/jetty-http/9.3.0.M2/jetty-http-9.3.0.M2.jar "http://central.maven.org/maven2/org/eclipse/jetty/jetty-http/9.3.0.M2/jetty-http-9.3.0.M2.jar"
  % Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
                                 Dload  Upload   Total   Spent    Left  Speed
100  110k  100  110k    0     0   501k      0 --:--:-- --:--:-- --:--:--  503k
mkdir -p lib/org/eclipse/jetty/jetty-io/9.3.0.M2/ && curl -o lib/org/eclipse/jetty/jetty-io/9.3.0.M2/jetty-io-9.3.0.M2.jar "http://central.maven.org/maven2/org/eclipse/jetty/jetty-io/9.3.0.M2/jetty-io-9.3.0.M2.jar"
  % Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
                                 Dload  Upload   Total   Spent    Left  Speed
100  105k  100  105k    0     0   479k      0 --:--:-- --:--:-- --:--:--  478k
mkdir -p lib/org/eclipse/jetty/jetty-jmx/9.3.0.M2/ && curl -o lib/org/eclipse/jetty/jetty-jmx/9.3.0.M2/jetty-jmx-9.3.0.M2.jar "http://central.maven.org/maven2/org/eclipse/jetty/jetty-jmx/9.3.0.M2/jetty-jmx-9.3.0.M2.jar"
  % Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
                                 Dload  Upload   Total   Spent    Left  Speed
100 21830  100 21830    0     0   158k      0 --:--:-- --:--:-- --:--:--  159k
mkdir -p lib/org/eclipse/jetty/jetty-server/9.3.0.M2/ && curl -o lib/org/eclipse/jetty/jetty-server/9.3.0.M2/jetty-server-9.3.0.M2.jar "http://central.maven.org/maven2/org/eclipse/jetty/jetty-server/9.3.0.M2/jetty-server-9.3.0.M2.jar"
  % Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
                                 Dload  Upload   Total   Spent    Left  Speed
100  441k  100  441k    0     0   902k      0 --:--:-- --:--:-- --:--:--  902k
mkdir -p lib/org/eclipse/jetty/jetty-util/9.3.0.M2/ && curl -o lib/org/eclipse/jetty/jetty-util/9.3.0.M2/jetty-util-9.3.0.M2.jar "http://central.maven.org/maven2/org/eclipse/jetty/jetty-util/9.3.0.M2/jetty-util-9.3.0.M2.jar"
  % Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
                                 Dload  Upload   Total   Spent    Left  Speed
100  357k  100  357k    0     0   801k      0 --:--:-- --:--:-- --:--:--  800k
mkdir -p lib/org/slf4j/slf4j-api/1.7.10/ && curl -o lib/org/slf4j/slf4j-api/1.7.10/slf4j-api-1.7.10.jar "http://central.maven.org/maven2/org/slf4j/slf4j-api/1.7.10/slf4j-api-1.7.10.jar"
  % Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
                                 Dload  Upload   Total   Spent    Left  Speed
100 32119  100 32119    0     0   206k      0 --:--:-- --:--:-- --:--:--  207k
```