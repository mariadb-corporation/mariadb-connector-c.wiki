## Dynamic Column types and definitions

### Dynamic column types
`enum enum_dynamic_column_type` defines the column types:

| type                | structure field       |
|-|-
| `DYN_COL_NULL`     | -                      |
| `DYN_COL_INT`      | `value.x.long_value` |
| `DYN_COL_UINT`     | `value.x.ulong_value` |
| `DYN_COL_DOUBLE`   | `value.x.double_value` |
| `DYN_COL_STRING`   | `value.x.string.value`, `value.x.string.charset` |
| `DYN_COL_DECIMAL`  | `value.x.decimal.value` |
| `DYN_COL_DATETIME` | `value.x.time_value` |
| `DYN_COL_DATE`     | `value.x.time_value` |
| `DYN_COL_TIME`     | `value.x.time_value` |
| `DYN_COL_DYNCOL`   | `value.x.string.value` |

#### Notes
* Values with type `DYN_COL_NULL` do not ever occur in dynamic columns blobs. 
* Type `DYN_COL_DYNCOL` means that the value is a packed dynamic blob. This is how nested dynamic columns are done.
* `DYN_COL_DECIMAL` type is not supported in MariaDB Connector/C yet, but in MariaDB Server >= 5.3

### Error codes
Most of dynamic column api functions return an error code, which is defined as `enum enum_dyncol_func_result`:




