# Metadata options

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