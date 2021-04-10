Creating and running your first project is easy. Use the `automacent-fwk-archetype` to generate project and run the included sample flow using the below command

```
mvn archetype:generate \
    -DarchetypeGroupId=com.automacent \
    -DarchetypeArtifactId=automacent-fwk-archetype \
    -DarchetypeVersion=1.2-SNAPSHOT \
    -DgroupId=<your.group.id> \
    -DartifactId=<your.archetype.id>
```

Navigate to the new project directory containing the generated `pom.xml` and run the below command
```
mvn clean install
```
After execution results can be found in `target/Reports/html/index.html` within the project base directory

![image](https://user-images.githubusercontent.com/8430794/98988007-02865680-254d-11eb-86d2-5c61ac829255.png)