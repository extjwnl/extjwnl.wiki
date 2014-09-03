extJWNL supports [Apache Maven](http://maven.apache.org) and makes available three artifacts in the group net.sf.extjwnl:
 * extjwnl - core library
 * extjwnl-utilities - examples, dictionary to map and database convertion tools
 * extjwnl-parent - parent project for the two modules above
 * extjwnl-data-wn21 - WordNet 2.1 (unix version) packaged as resource
 * extjwnl-data-wn30 - WordNet 3.0 (unix version) packaged as resource
 * extjwnl-data-wn31 - WordNet 3.1 (unix version) packaged as resource

To add extJWNL to your project, add the following to your `pom.xml`
```xml
<dependency>
    <groupId>net.sf.extjwnl</groupId>
    <artifactId>extjwnl</artifactId>
    <version>1.8.0</version>
</dependency>
```

To use WordNet from extJWNL resource data file, add the following to your `pom.xml`
```xml
<dependency>
    <groupId>net.sf.extjwnl</groupId>
    <artifactId>extjwnl-data-wn31</artifactId>
    <version>1.2</version>
</dependency>
```
and create dictionary instance:
```java
Dictionary d = Dictionary.getDefaultResourceInstance();
```

If you use database-backed dictionary stored in MySQL, add the following to your `pom.xml`
```xml
<dependency>
    <scope>runtime</scope>
    <groupId>mysql</groupId>
    <artifactId>mysql-connector-java</artifactId>
    <version>5.1.22</version>
</dependency>
```