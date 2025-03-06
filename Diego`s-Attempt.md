## Dependencies
1. **Apache Tomcat 9** - Application server where Geocitizen was deployed.
2. **PostgreSQL** - Database used to store the application information.
3. **Liquibase** - Tool for database version management.
4. **Maven** - Project object model (POM).
5. **JDK 11 o superior**

## Blockers Encountered

### **1. Tomcat did not start correctly**  
   - **Error:** `Failed to start tomcat.service`.  
   - **Solution:**
     - Checked the logs with `journalctl -xeu tomcat.service`.
     - Ran `systemctl daemon-reload`.
     - Checked the permissions of the startup scripts in Tomcat and executed them with:  
       ```bash
       sudo chmod +x /opt/tomcat/apache-tomcat-9.0.100/bin/*.sh
       ```
     - Verified the presence of `setclasspath.sh` and restored it if missing:  
       ```bash
       cp /opt/tomcat/apache-tomcat-9.0.100/bin/catalina.sh /opt/tomcat/apache-tomcat-9.0.100/bin/setclasspath.sh
       chmod +x /opt/tomcat/apache-tomcat-9.0.100/bin/setclasspath.sh
       ```
     - Restarted Tomcat:  
       ```bash
       sudo systemctl restart tomcat
       ```
     - Enabled Tomcat service:  
       ```bash
       sudo systemctl enable tomcat
       ```

### **2. Application in status 404 after deployment**  
   - **Error:** `HTTP Status 404 - Not Found`.  
   - **Solution:**  
     - Verified that the `citizen.war` file was correctly deployed to `/opt/tomcat/webapps/`.
     - Reviewed Tomcat logs with:  
       ```bash
       sudo tail -50 /opt/tomcat/apache-tomcat-9.0.100/logs/catalina.out
       ```
     - Confirmed that Tomcat was running with:  
       ```bash
       sudo systemctl status tomcat
       ```
     - Finally, tested the service with:  
       ```bash
       curl -I http://localhost:8080/citizen/
       ```
       Obtaining a `200 OK` response.

### **3. Empty database and no initial data**  
   - **Error:** When querying `/users`, the table was empty.  
   - **Solution:**  
     - Reviewed the logs (`tail -50 catalina.out`) and detected the message:  
       ```plaintext
       “User already exists”
       ```
     - Verified that the `users` table in PostgreSQL was empty.
     - Manually tested inserting an initial user record.

### **4. Could not create users in the API (`400 Bad Request`)**  
   - **Error:** `User already exists`.  
   - **Solution:**  
     - Checked the database to confirm that the user did not exist before making the request.
     - Verified the API request payload.
     - Reviewed logs for more details on validation errors.

### **5. Database errors (Liquibase)**  
   - **Error:** No data was inserted in the database when starting the application.  
   - **Solution:**  
     - Reviewed Liquibase files (`structure.yaml`, `mainChangeLog.xml`, `data.sql`).
     - Validated the connection to PostgreSQL.
     - Manually executed data insertion in `issue_types`.

### **6. Authentication issues with PostgreSQL (MD5 vs scram-sha-256)**  
   - **Error:** PostgreSQL rejected connections due to authentication mismatch.  
   - **Solution:**  
     - Reviewed the `pg_hba.conf` file and updated the authentication method if needed:  
       ```bash
       sudo sed -i 's/scram-sha-256/md5/g' /etc/postgresql/*/main/pg_hba.conf
       ```
     - Restarted PostgreSQL:  
       ```bash
       sudo systemctl restart postgresql
       ```
     - Verified access for the `postgres` user and reset the password if needed:  
       ```sql
       ALTER USER postgres PASSWORD 'admin123';
       ```
     - Ensured the `geocitizen_user` exists and has the correct password:  
       ```sql
       CREATE USER geocitizen_user WITH ENCRYPTED PASSWORD '1234';
       ```
     - Checked database ownership and permissions:  
       ```sql
       ALTER DATABASE geocitizen OWNER TO geocitizen_user;
       GRANT ALL PRIVILEGES ON DATABASE geocitizen TO geocitizen_user;
       ```
     - Confirmed PostgreSQL service is active:  
       ```bash
       systemctl is-active --quiet postgresql || sudo systemctl restart postgresql
       ```
