* Run Integration Tests profile:
```shell
mvn clean install -P integrationTests-wildfly
```

* Run default profile (excluding Integration Tests):
```shell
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