* Run Integration Tests profile:
```xml
mvn clean install -P integrationTests-wildfly
```

* Run default profile (excluding Integration Tests):
```xml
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