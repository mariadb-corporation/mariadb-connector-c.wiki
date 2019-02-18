# Differences between MariaDB and MySQL Connector/C

## History and License

Even if MariaDB Connector/C and MySQL Connector/C have common roots (namely the version 3.23.51 from the year 2003 which was published under the LGPL), both have some differences.

While MySQL Connector/C (or libmysql) was further developed under the GPL, MariaDB Connector/C was newly developed based on MySQL 3.23.51.
Major enhancements, such as the prepared statement API and numerous protocol extensions have been integrated from mysqlnd extension of the PHP project. The first version of MariaDB Connector/C was released in 2012.

 In contrast to MySQL Connector/C, MariaDB Connector/C is licensed under the LGPL license and thus can be integrated and used free of charge in almost all (including commercial/closed source) projects.

## API

API functions which are supported by both MySQL and MariaDB Connector/C are prefixed with "mysql", MariaDB specific features are prefixed with "mariadb".

**Example:**

* `mysql_real_connect`
* `mariadb_stmt_execute_direct`

No rule without exception: For example, the mysql_optionsv function only exists in MariaDB Connector / C. It was added as an extension of the existing mysql_options function to allow a function call with a variable number of parameters.

### Unsupported API functions

#### Unsupported functions in MariaDB Connector/C
* `mysql_reset_server_public_key`
* `mysql_result_metadata`  (scheduled for MariaDB C/C 3.1)
* `mysql_binlog_*` (The binlog replication API in MariaDB C/C 3.1 has a different interface)

#### Unsupported functions in MySQL Connector/C
* `mariadb_connection` 
* `mysql_optionsv`
* `mysql_get_info`
* `mariadb_reconnect`
* `mariadb_cancel`
* `mariadb_stmt_execute_direct`
* `mysql_stmt_warning_count`
* `mysql_get_timeout_value/ms`
* `mariadb_dyncol-*` (dynamic column api)
* `mysql_async_*`  (asynchronous/non-blocking API)
* `mariadb_rpl_*` (replication/binlog API)
