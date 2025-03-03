Milestone 1 - Documented Dependencies, Blockers, and Solutions

## Dependencies
1. **Apache Tomcat 9** - Application server where Geocitizen was deployed.
2. **PostgreSQL** - Database used to store the application information.
3. **Liquibase** - Tool for database version management.
4. **Maven** - Project object model (POM).
5. **JDK 11 o superior**

## Blockers Encountered
### **Tomcat did not start correctly** 

   - Error: `Failed to start tomcat.service`.

 **Solution:**
- Checked the logs with `journalctl -xeu tomcat.service`.
- Ran `systemctl daemon-reload`.
- Checked the permissions of the startup scripts in Tomcat and executed them with `sudo chmod +x /opt/tomcat/apache-tomcat-9.0.100/bin/*.sh`.
- Finally, Tomcat was restarted with `sudo systemctl restart tomcat`.

### **Application in status 404 after deployment**. 
 
   - Error: `HTTP Status 404 - Not Found`.

  **Solution:**  
- Verified that the `citizen.war` file was correctly deployed to `/opt/tomcat/webapps/`.
- Reviewed Tomcat logs with `sudo tail -50 /opt/tomcat/apache-tomcat-9.0.100/logs/catalina.out`.
- It was confirmed that Tomcat was running with `sudo systemctl status tomcat`.
- Finally, it was tested with `curl -I http://localhost:8080/citizen/`, obtaining a `200 OK` code.

### **empty database and no initial data**.
  
   - Error: When querying `/users`, the table was empty.

  ** Solution:** 
 
- Reviewed the logs (`tail -50 catalina.out`) and detected the message `“User already exists”`.
- Verified that the `users` table in PostgreSQL was empty.
- The user record was tested again.

### **Could not create users in the API (`400 Bad Request`)**.  

   - Error: `User already exists`.

  **Solution:**
 

- Checked the database and verified that the user did not exist before making the request.

### **Database errors (Liquibase)**.

   - Error: No data was inserted in the database when starting the application.

  **Solution:**
  
- Reviewed Liquibase files (`structure.yaml`, `mainChangeLog.xml`, `data.sql`).
- Validated the connection to PostgreSQL.
- Manually executed data insertion in `issue_types`.

## Solutions Implemented
1. Configure and restart `Tomcat` until it is working properly.
2. Successful deployment of `Geocitizen` in Tomcat, ensuring that files are correctly located.
3. Verification and execution of `Liquibase` to guarantee a functional database.
4. API testing using `curl` to validate endpoints such as `/map`, `/auth/signUp` and `/users`.

## Next Steps
- Resolve authentication issue in the login API.
- Configure and test email sending functionality if needed.
- Continue functionality testing on remaining endpoints.