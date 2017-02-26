Welcome to the mvn-persistence-parent wiki!

If initial no db exists your can create an empty db from the persistence.xml by run following command:
```bash
mvn -Pcreate-empty-db,create-db -B -Dmaven.test.skip=true -DskipTests --threads 8 clean install
```
This executes the maven profile create-empty-db and create-db that will create a new db that is specified in the persistence.xml

You run this command on the init project. That creates all dll scripts for create a db schema from the persistence.xml.

If the db already exists an you want to truncate the test db than you can run following command:
```bash
mvn -Pcreate-db -B -Dmaven.test.skip=true -DskipTests --threads 8 clean install
```