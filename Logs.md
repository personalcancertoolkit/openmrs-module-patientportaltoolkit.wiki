The logs for this project can be divided into three streams namely Apache Access Logging, Tomcat Access Logging and Tomcat Action/Event Logging. This allows us to maintain proper logs.

## Apache Access Logging

* Apache log settings file - `/etc/apache2/apache2.conf`
* Apache log settings file content -
```
Mutex file:${APACHE_LOCK_DIR} default
PidFile ${APACHE_PID_FILE}
Timeout 300
KeepAlive On
MaxKeepAliveRequests 100
KeepAliveTimeout 5
User ${APACHE_RUN_USER}
Group ${APACHE_RUN_GROUP}
HostnameLookups Off
ErrorLog ${APACHE_LOG_DIR}/error.log
LogLevel warn
IncludeOptional mods-enabled/*.load
IncludeOptional mods-enabled/*.conf
Include ports.conf
<Directory />
        Options FollowSymLinks
        AllowOverride None
        Require all denied
</Directory>

<Directory /usr/share>
        AllowOverride None
        Require all granted
</Directory>

<Directory /var/www/>
        Options Indexes FollowSymLinks
        AllowOverride None
        Require all granted
</Directory>
AccessFileName .htaccess
<FilesMatch "^\.ht">
        Require all denied
</FilesMatch>
LogFormat "%v:%p %h %l %u %t \"%r\" %>s %O \"%{Referer}i\" \"%{User-Agent}i\"" vhost_combined
LogFormat "%h %l %u %t \"%r\" %>s %O \"%{Referer}i\" \"%{User-Agent}i\"" combined
LogFormat "%h %l %u %t \"%r\" %>s %O" common
LogFormat "%{Referer}i -> %U" referer
LogFormat "%{User-agent}i" agent
IncludeOptional conf-enabled/*.conf
IncludeOptional sites-enabled/*.conf
``` 
* Access logging files location - `/var/log/apache2/`

## Tomcat Access Logging
* Tomcat server settings file - `/etc/tomcat6/server.xml`
* Tomcat Server File Content - 
```
<Valve className="org.apache.catalina.valves.AccessLogValve" directory="logs"  
               prefix="localhost_access_log." suffix=".txt" pattern="combined" resolveHosts="true"/>
```
* Tomcat Logs Location - `/var/log/tomcat6/`

## Tomcat Event/Action Logging
* Tomcat User Action/Event Log Settings File - `/var/lib/tomcat6/webapps/openmrs/WEB-INF/classes/log4j.xml`
* Tomcat User Action Logs Lines - 
```
<appender name="PPTLogs" class="org.apache.log4j.RollingFileAppender">
		<param name="append" value="false"/>
		<param name="maxFileSize" value="100KB" />
		<param name="maxBackupIndex" value="5" />
		<param name="file" value="/usr/share/tomcat6/.OpenMRS/pptinfo.log"/>
		<layout class="org.apache.log4j.PatternLayout">
			<param name="ConversionPattern" value="%d{dd MMM yyyy HH:mm:ss,SSS zzz} %p %c{1} %m %n"/>
		</layout>
	</appender>

<logger name="org.openmrs.module.patientportaltoolkit">
	<level value="INFO" />
	<appender-ref ref="PPTLogs"/>
	</logger>
```

The file location can be /usr/share/tomcat6/.OpenMRS/ (where OpenMRS files are generally stored) or it can be specified at any location that tomcat can write to.

The format of the data is 
```
date time timezone messageType fileLoggingTheMessage userID username functionToken url methodType clientBrowserAndSystem

example:
15 Jun 2016 13:52:28,359 EDT INFO RemoveRelationshipFragmentController 8-3 john REQUEST_RELATIONSHIPREMOVE_FRAGMENT /openmrs/patientportaltoolkit/patientconnections.page GET Mozilla/5.0 (Macintosh; Intel Mac OS X 10_11_4) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/51.0.2704.84 Safari/537.36
```