Σύμφωνα με τις [προαπαιτήσεις του Vtiger](https://community.vtiger.com/help/vtigercrm/administrators/installation.html#pre-requisites):

* storage_engine = InnoDB
* local_infile = ON (under [mysqld] section)
* sql_mode = empty (or NO_ENGINE_SUBSTITUTION) for MySQL 5.6+

Για επιβεβαιώσουμε οτι το mariaDB τα έχει ενεργά, ελέγχουμε με τις παρακάτω εντολές:

**Storage Engine:**
```
show global variables like 'default_storage_engine';
+------------------------+--------+
| Variable_name          | Value  |
+------------------------+--------+
| default_storage_engine | InnoDB |
+------------------------+--------+
```

**Local infile:**
```
show global variables like 'local_infile';
+---------------+-------+
| Variable_name | Value |
+---------------+-------+
| local_infile  | ON    |
+---------------+-------+
```
**Sql Mode:**
```
 show global variables like 'sql_mode';
+---------------+--------------------------------------------+
| Variable_name | Value                                      |
+---------------+--------------------------------------------+
| sql_mode      | NO_AUTO_CREATE_USER,NO_ENGINE_SUBSTITUTION |
+---------------+--------------------------------------------+
```