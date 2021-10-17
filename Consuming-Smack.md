Consuming Smack using Maven consists of the following configurations:

### In the pom.xml file of the consuming application

Add the repository to the distributionManagement element:
```
  ...
  <distributionManagement>
    ...
    <repository>
      <id>github</id>
      <name>GitHub Apache Maven Packages</name>
      <url>https://maven.pkg.github.com/smacklib/dev_smack</url>
    </repository>
    ...
  </distributionManagement>
```
... and add the actual dependency for smack:
```
  <dependencies>
    ...
    <dependency>
      <groupId>micbinz</groupId>
      <artifactId>smack</artifactId>
      <version>11.398</version>
    </dependency>
    ...
  </dependencies>
  ...
```

### In Maven settings.xml

'settings.xml' is normally located in your .m2 folder that is in your home dir. If it does not exist, which is the default, then you can find a canonical empty settings.xml in the [Maven Settings Reference](http://maven.apache.org/settings.html).

In this file add the GitHub server and a personal access token (PAT) that you generated on GitHub:
```
<servers>
  <server>
    <id>github</id>
    <username>donduck</username>
    <password>313___PAT__c2a</password>
  </server>
</servers>
```

Note that currently no public/anonymous access is possible (see this [discussion](https://github.community/t/download-from-github-package-registry-without-authentication/14407/44)). Create a PAT for downloading.
