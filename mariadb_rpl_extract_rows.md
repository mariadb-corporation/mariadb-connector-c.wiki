## Name

mariadb_rpl_extract_row_data - Extract a list of rows from row event.

## Synopsis
```C
#include <mariadb_rpl.h>

MARIADB_RPL_ROW * 
mariadb_rpl_extract_rows(MARIADB_RPL *rpl,
                         MARIADB_RPL_EVENT *tm_event,
                         MARIADB_RPL_EVENT *row_event)
```

## Description
Extracts row data from a row event.

### Parameter
* `rpl` is a handle, which was previously allocated by [mariadb_rpl_init()](mariadb_rpl_init).

### Notes
* Client error codes are listed in `errmsg.h` header file, server error codes are listed in `mysqld_error.h` header file of the server source distribution.

### History
This function was added in MariaDB Connector/C version 3.3.5

## See also
* [mariadb_rpl_errno()](mariadb_rpl_errno)
