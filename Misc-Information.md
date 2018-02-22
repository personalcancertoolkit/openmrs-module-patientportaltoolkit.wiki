### For Having a custom error page
* Please edit the uiframework module uiError.jsp page to represent something similar to this:
```
<%@ include file="/WEB-INF/template/include.jsp"%>
<%@ include file="/WEB-INF/template/header.jsp"%>

<h1>There's a Problem</h1>

<h2>Click on this <a href="/openmrs/login.htm">link</a> to go back to the home page</h2>

<%@ include file="/WEB-INF/template/footer.jsp"%>
```
***


* [Securing a Server with LetsEncrypt in Digital Ocean for Apache](https://www.digitalocean.com/community/tutorials/how-to-secure-apache-with-let-s-encrypt-on-ubuntu-16-04) - This improves security of data interaction(uses https instead of http in the browser)
* [Creating a Swap File](http://www.cyberciti.biz/faq/linux-add-a-swap-file-howto/) - This is required some times if a server has very low ram but, higher memory is required temporarily, the swap file helps the process use it to complete the process. If there will be a constant demand for memory, it is advised to increase the ram for the server.
* To displays all the environmental variables - `printenv`
* To Send a file to a server box -  `scp pptv4.sql root@104.236.20.45:/home/`
* To run the SQL file in mysql: 
```
mysql -u root -p
show databases;
drop database openmrs;
create database openmrs;
use openmrs;
source /home/pptv4.sql
exit
```
or 
```
 mysql -u root -p openmrs < ppt_v10.sql 
```
* To reload tomcat - `sudo service tomcat6 restart`
* To check tomcat logs - `sudo tail -n 500 -f /var/log/tomcat6/catalina.out`
* [To update the wiki with UML documents](http://stackoverflow.com/questions/32203610/how-to-integrate-uml-diagrams-into-gitlab-or-github)

### Build History

 * https://travis-ci.org/maurya/openmrs-module-patientportaltoolkit

### Coveralls
 * https://coveralls.io/github/maurya/openmrs-module-patientportaltoolkit

### Codacy
 * https://www.codacy.com/app/maurya/openmrs-module-patientportaltoolkit

### System Administration

#### Tomcat logs - 
```
sudo tail -fn 1000 tomcat8/catalina.out
```
#### 504 Gateway Time-out 
- Check tomcat
### Timezone Setup
```
sudo timedatectl set-timezone America/Indiana/Indianapolis
sudo apt-get update
sudo apt-get install ntp
```

### Sample Data entry into Symptom Management
```
INSERT INTO `symptom_managment`.`response_data`
(`id`,
`user_id`,
`session_id`,
`quiz_id`,
`question_id`,
`response`,
`response_link`,
`mdata_type`,
`metadata`,
`timestamp`)
VALUES
('x','y', 'z', '100300205', '1003002006', '4', 'Please indicate, on a scale of 0 - 10, the severity of your lack of appetite symptoms during the past week.', 'symptom_report', 'mdata', '2017-05-10 13:00:31'),
 ('x','y', 'z', '100300205', '1003002009', '3', 'Please indicate, on a scale of 0 - 10, the severity of your lack of appetite symptoms during the past week.', 'symptom_report', 'mdata', '2017-05-10 13:00:48'),
 ('x','y', 'z', '100300205', '1003002015', '6', 'Please indicate, on a scale of 0 - 10, the severity of your lack of appetite symptoms during the past week.', '', 'mdata', '2017-05-10 13:00:58'),
 ('x','y', 'z', '100300205', '1003002018', '1', 'Please indicate, on a scale of 0 - 10, the severity of your lack of appetite symptoms during the past week.', '', 'mdata', '2017-05-10 13:01:15'),
 ('x','y', 'z', '100300205', '1003002021', '6', 'Please indicate, on a scale of 0 - 10, the severity of your lack of appetite symptoms during the past week.', '', 'mdata', '2017-05-10 13:01:25'),
 ('x','y', 'z', '100300205', '1003002027', '5', 'Please indicate, on a scale of 0 - 10, the severity of your lack of appetite symptoms during the past week.', '', 'mdata', '2017-05-10 13:01:58'),
 ('x','y', 'z', '100300205', '1003002039', '7', 'Please indicate, on a scale of 0 - 10, the severity of your lack of appetite symptoms during the past week.', 'symptom_report', 'mdata', '2017-05-10 13:02:05'),
 ('x','y', 'z', '100300205', '1003002042', '4', 'Please indicate, on a scale of 0 - 10, the severity of your lack of appetite symptoms during the past week.', 'symptom_report', 'mdata', '2017-05-10 13:02:19'),
 ('x','y', 'z', '100300205', '1003002048', '7', 'Please indicate, on a scale of 0 - 10, the severity of your lack of appetite symptoms during the past week.', '', 'mdata', '2017-05-10 13:02:26'),
 ('x','y', 'z', '100300205', '1003002051', '1', 'Please indicate, on a scale of 0 - 10, the severity of your lack of appetite symptoms during the past week.', 'symptom_report', 'mdata', '2017-05-10 13:02:34'),
 ('x','y', 'z', '100300205', '1003002069', '8', 'Please indicate, on a scale of 0 - 10, the severity of your lack of appetite symptoms during the past week.', 'symptom_report', 'mdata', '2017-05-10 13:02:47'),
 ('x','y', 'z', '100300205', '1003002072', '5', 'Please indicate, on a scale of 0 - 10, the severity of your lack of appetite symptoms during the past week.', 'symptom_report', 'mdata', '2017-05-10 13:02:53');

```



Find out if a MySQL connection is using SSL

```
SELECT processlist_id, processlist_user, processlist_host, connection_type, variable_value AS cipher FROM performance_schema.threads t JOIN performance_schema.status_by_thread sbt ON (t.thread_id = sbt.thread_id AND sbt.variable_name = 'Ssl_cipher_list' ) WHERE connection_type IS NOT NULL\G
```
Response should have 
```
  processlist_id: 1620
processlist_user: openmrs_user
processlist_host: localhost
 connection_type: SSL/TLS
          cipher: DHE-RSA-AES256-SHA:DHE-RSA-AES128-SHA:AES128-RMD:DES-CBC3-RMD:DHE-RSA-AES256-RMD:DHE-RSA-AES128-RMD:DHE-RSA-DES-CBC3-RMD:AES256-SHA:RC4-SHA:RC4-MD5:DES-CBC3-SHA:DES-CBC-SHA:EDH-RSA-DES-CBC3-SHA:EDH-RSA-DES-CBC-SHA:AES128-SHA:AES256-RMD
```
