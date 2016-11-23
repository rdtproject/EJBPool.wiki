* Run Integration Tests profile:
`mvn clean install -P integrationTests-wildfly`

* Run default profile (excluding Integration Tests):
`mvn clean install`

* Default profile:
`
	<profiles>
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
`


```javascript
function test() {
    console.log('Test passed!');
}
```