Consuming Smack using Maven consists of the following configurations:

### In the pom.xml file of the consuming application

Add the repository to the distributionManagement element:
```
  <distributionManagement>

  ...

   <repository>
     <id>github</id>
     <name>GitHub Apache Maven Packages</name>
     <url>https://maven.pkg.github.com/michab66/dev_smack</url>
   </repository>

   ...

  </distributionManagement>
```

### In Maven settings.xml

This file is normally located in your .m2 folder that is in your home dir.

In this file add the GitHub server:
```
<servers>
  <server>
    <id>github</id>
    <username>michab66</username>
    <password>990e9860___PAT__704c2a</password>
  </server>
</servers>
```

Note that currently no public/anonymous access is possible (see this [discussion](https://github.community/t/download-from-github-package-registry-without-authentication/14407/44). Create a PAT for downloading.
