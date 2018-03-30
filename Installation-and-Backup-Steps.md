## Installation
## Backup and Restore

Backup
`docker exec toolkit-refapp-mysql /usr/bin/mysqldump -u root --password=root openmrs > backup.sql`

Restore
`cat backup.sql | docker exec -i toolkit-refapp-mysql /usr/bin/mysql -u root --password=root openmrs`
