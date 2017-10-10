##Freight Management
### Sample Spring boot project.

_**This is a project to find all paths and cost between two locations.**_

**Used Technology :** 
* Spring Boot-1.5.7
* Spring data jpa
* Google map api
* Mysql database
* Tomcat Web Server!

To run this project you have to follow below steps:

1. Setup you favourite java IDE which can run Spring based projects.
2. Setup mysql server. Skip if you have already.
3. Setup gradle. Skip if you have already.
4. Download or clone this project.

5. Configure Database :
   1.  Connect to your mysql server with your credential. Mine is username: root,Password : admin
   2.  Run DDL from "_**FreightManagement/server-config/database/freight_management_ddl.sql**_"
   3.  Run DML from "**_FreightManagement/server-config/database/freight_management_ddl.sql_**"
   4.  Thats fine for database setup
    
6. Configure project : 
    *  Change database properties in "_**FreightManagement/src/main/resources/application.properties**_". 
    change following data.
`    spring.datasource.url=jdbc:mysql://localhost:3306/freight_management `
    `spring.datasource.username=root`
    `spring.datasource.password=admin`
    * Change on logback file "_**FreightManagement/src/main/resources/application.properties**_"
     Change ` <property name="DEV_HOME" value="c:/logs" />` value to your favourate location. Unix user must need to change log location.
    *  Project setup almost done.
     
 7. Open command promt. Goto project directory. 
 8. Run following command "**gradle clean build -x test**". Because test code not yet ready.
 9. If clean build success then run "`gradle bootrun`". This command run application on tomcat web server.
 10. I think that's all to setup project.
    




