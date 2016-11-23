* Run Integration Tests profile:
```bash
mvn clean install -P integrationTests-wildfly
```

* Run default profile (excluding Integration Tests):
```bash
mvn clean install
```

* Default profile:
```xml
<profile>
	<id>skip-int-tests</id>
	<activation>
		<activeByDefault>true</activeByDefault>
	</activation>
	<build>
		<plugins>
			<plugin>
                            ...
			</plugin>
		</plugins>
	</build>
</profile>
```