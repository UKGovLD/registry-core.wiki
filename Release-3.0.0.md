Version 3.0.0 is a major release of registry-core which updates internal dependencies with significant impact.

Before you upgrade to version 3.0.0, read the following list of dependency updates
and ensure that your Registry environment is compatible.
Then read the [Further Compatibility Changes](#further-compatibility-changes) section.

### System Updates
* Java 8 -> 21

### Internal Library Updates

* Appbase 3.1.13 -> 4.0.12
* Lib 3.1.8 -> 4.0.7

### Dependency Updates

* Jersey 2.25.1 -> 3.1.11
* Tomcat 7.0.107 -> 11.0.10
* Jena Libraries 3.9.0 -> 5.6.0
* Fuseki Server 3.9.0 -> 5.6.0
* Shiro 1.13.0 -> 2.2.1

### Technical Changes

* Changed servlet infrastructure from Javax to Jakarta.
* Retained Javax dependencies for compatibility with OAuth library and STOMP messaging library.

### Further Compatibility Changes

To prevent spurious system output, run with the following JVM options:
```
-Dtomcat.util.scan.StandardJarScanFilter.jarsToSkip=derby*.jar
-Dorg.apache.lucene.store.MMapDirectory.enableMemorySegments=false
--add-opens=java.base/java.net=ALL-UNNAMED
--enable-native-access=ALL-UNNAMED
--add-opens=java.rmi/sun.rmi.transport=ALL-UNNAMED
--add-opens=java.base/java.lang=ALL-UNNAMED
--add-modules jdk.incubator.vector
```

If you have enabled text indexing on your Registry dataset,
the text index is no longer valid due to the Jena Fuseki version upgrade from 3.x to 5.x.
Therefore, before you run the Registry, you must delete the existing text index (located by the `basestore.index` property in your `app.conf` configuration file), then rebuild it (log in, open the Admin panel in the UI, then "Rebuild text index").




