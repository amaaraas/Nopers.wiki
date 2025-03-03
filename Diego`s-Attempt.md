Milestone 1 - Documented Dependencies, Blockers, and Solutions

## Dependencies
1. **Apache Tomcat 9** - Application server where Geocitizen was deployed.
2. **PostgreSQL** - Database used to store the application information.
3. **Liquibase** - Tool for database version management.
4. **Maven** - Project object model (POM).
5. **JDK 11 o superior**

## Blockers Encountered
1. **Tomcat did not start correctly  
   - Error: `Failed to start tomcat.service`.

 **Solution:**
- Checked the logs with `journalctl -xeu tomcat.service`.
- Ran `systemctl daemon-reload`.
- Checked the permissions of the startup scripts in Tomcat and executed them with `sudo chmod +x /opt/tomcat/apache-tomcat-9.0.100/bin/*.sh`.
- Finally, Tomcat was restarted with `sudo systemctl restart tomcat`.

2. **Application in status 404 after deployment**.  
   - Error: `HTTP Status 404 - Not Found`.
   - Solution: Verified the correct decompression of `citizen.war`, and that Tomcat deployed correctly with `catalina.out`.

3. **empty database and no initial data**.  
   - Error: When querying `/users`, the table was empty.
   - Solution: `Liquibase` scripts (`data.sql`, `enum-types.sql`, `structure.yaml`) were applied.

4. **Could not create users in the API (`400 Bad Request`)**.  
   - Error: `User already exists`.
   - Solution: Checked the database and verified that the user did not exist before making the request.

## Solutions Implemented
1. Configure and restart `Tomcat` until it is working properly.
2. Successful deployment of `Geocitizen` in Tomcat, ensuring that files are correctly located.
3. Verification and execution of `Liquibase` to guarantee a functional database.
4. API testing using `curl` to validate endpoints such as `/map`, `/auth/signUp` and `/users`.

## Next Steps
- Resolve authentication issue in the login API.
- Configure and test email sending functionality if needed.
- Continue functionality testing on remaining endpoints.