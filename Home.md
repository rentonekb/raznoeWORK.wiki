Добавление пользователя zabbix для мониторинга postgres
1. CREATE USER zbx_monitor WITH PASSWORD '<PASSWORD>' INHERIT; - Cоздаем пользователя 
2. GRANT pg_monitor TO zbx_monitor; - Добавляем пользователя в группу **pg_monitor**
https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/db/postgresql_agent2