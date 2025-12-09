```bash
mvn clean package -f 'pom.xml' -pl orders-chart -am -DappVersion=1.2.3
mvn clean package -f 'pom.xml' -pl payments-chart -am -DappVersion=0.1.1
```


```bash
mvn build-helper:parse-version versions:set "-DnewVersion=${parsedVersion.majorVersion}.${parsedVersion.minorVersion}.${parsedVersion.nextIncrementalVersion}" versions:commit scm:checkin "-Dmessage='Version bump'"
```