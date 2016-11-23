* Run Integration Tests profile:
```shell
mvn clean install -P integrationTests-wildfly
```

* Run default profile (excluding Integration Tests):
```shell
mvn clean install
```

* Default profile (skipping long running int tests):
```xml
<profile>
	<id>skip-int-tests</id>
	<activation>
		<activeByDefault>true</activeByDefault>
	</activation>
	<build>
             ...
	</build>
</profile>
```