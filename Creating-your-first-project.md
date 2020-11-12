Creating and running your first project is easy. Use the `automacent-fwk-archetype` to generate project and run the included sample flow using the below command

```
mvn archetype:generate \
    -DarchetypeGroupId=com.automacent \
    -DarchetypeArtifactId=automacent-fwk-archetype \
    -DarchetypeVersion=1.1-SNAPSHOT \
    -DgroupId=<your.group.id> -DartifactId=<your.archetype.id>
```

Navigate to the new project directory containing the generated `pom.xml` and run the below command
```
mvn clean install
```
After execution results can be found in `target/Reports/html/index.html` within the project base directory
![image](https://user-images.githubusercontent.com/8430794/98987925-e682b500-254c-11eb-876a-dcb74b6a8583.png)