### Set env
* Create `env-configs.properties` from `env-configs.properties.default`
* Ask your team if you dont have `USERNAME` and `PASSWORD`
![image](https://github.com/user-attachments/assets/a4de5d1d-a003-4d28-9912-9b2cc0a5cfdf)

### Run demo web
* Go to root folder of project, where `pom.xml` exist and run:
 >mvn test -P runner -Dcucumber.filter.tags="@api and not @skip"
