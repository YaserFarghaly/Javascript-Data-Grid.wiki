# Datagrid global options

| Key word            | Required | Description                                                                                  |
|---------------------|----------|----------------------------------------------------------------------------------------------|
| read_only           | no       | read only datagrid, Boolean                                                                  |
| selector            | no       | selector check box, Boolean                                                                  |
| selector_start      | no       | checkbox position at column, Boolean                                                       |
| selector_label      | no       | selector column label default ''                                                             |
| locale              | no       | locale if not specified browser locale will be used                                          |
| input_date_format   | no       | iso8601 or integer for unix date time                                                        |
| insert_key          | no       | shortcut key for insert default is ctrl+KeyI                                                 |
| unselect_key        | no       | shortcut key to unselect row default is shift+KeyU                                           |
| delete_key          | no       | shortcut key to delete selected rows defalt is shift+KeyD\|Delete , delete button or shift+D |
| output_date_locale  | no       | output date formate locale                                                                   |
| output_date_options | no       | output date format locale options                                                            |

# Metadata columns options
Override global options
| Key word      | Required | Description                                                                                                                             |
|---------------|----------|-----------------------------------------------------------------------------------------------------------------------------------------|
| name          | yes      | column name                                                                                                                             |
| type          | yes      | text, number date, boolean                                                                                                              |
| label         | no       | column label to display                                                                                                                 |
| extended_sort | no       | sort columns array of columns positions ex [1,2]                                                                                        |
| display       | no       | if set to false column will not be hidden                                                                                               |
| primary_key   | no       | to be included in json output                                                                                                           |
| max           | no       | to validate the maximum value                                                                                                           |
| min           | no       | to validate the minimum value                                                                                                           |
| in            | no       | to validate column valid values array                                                                                                   |
| nowrap        | no       | to prevent text warpping default is false                                                                                               |
| required      | no       | to validate not null columns, valid values true or false                                                                                |
| locale        | no       | colun locale, default is browser locale ex 'en-GB'                                                                                      |
| validator     | no       | name of column validator class                                                                                                          |
| editor        | no       | name of column editor class                                                                                                             |
| options       | no       | locale options provided as object ex {                 minimumFractionDigits: 2,                 maximumFractionDigits: 2             } |
| sortable      | no       | default is true,                                                                                                                        |
| width         | no       | column width                                                                                                                            |
| computed      | no       | to set the column as computed, if included the column value will be computed in overloaded method ex post-insert                        |
| v_align       | no       | vertical align of text, accept valid css value                                                                                          |
| h_align       | no       | horional aligne of text, accept valid css value                                                                                         |
| default       | no       | column default value, if column type is date expect date object                                                                         |