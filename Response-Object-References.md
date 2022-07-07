## 1. getTableList()
  
```
* Get All Table List
Tables getTableList() throws SQLException;
```
  

**Tables**  
| name | type |
| ------ | ------ |
| sourceTables | `List<Table>` |
| destinationTables | `List<Table>` |
| tableAddCount | Integer |
| columnUpdateCount | Integer |
| columnAddCount | Integer |
  
**Table**  
| name | type | description |
| ------ | ------ | ------ | 
| table_name | String | |
| status | Integer | 1 : new, 2: update, 3: delete |
| columns | `List<Column>` | |
| deletedColumnCount | Integer | |
| newColumnCount | Integer | |
| updateColumnCount | Integer | |
  
**Column**  
| name | type | description |
| ------ | ------ | ------ | 
| column_name | String | |
| status | Integer | 1 : new, 2: update, 3: delete |
  
<br>
<br>

## 2. getSourceTableData(String tableName, long last, int count)  
```
* Get Source Table Data
* if count is 0, it will get all rows of table.
SourceTableData getSourceTableData(String tableName, long last, int count);
```
  
**SourceTableData**  
| name | type | description |
| ------ | ------ | ------ | 
| data | `List<Map<String, Object>>` | table data (with updatedColumns, newColumns, deletedColumns) |
| recordTotal | Integer | entire data count |
| insertTotal | Integer | added row (compared with destiation data) count |
| updateTotal | Integer | updated row (compared with destiation data) count |
| last | long | `SELECT ~ FROM (table) LIMIT last, count` |
| count | long | `SELECT ~ FROM (table) LIMIT last, count` |  

<br>
<br>

## 3. getDestinationTableData(String tableName, long last, int count)  
```
* Get Destination Table Data
* if count is 0, it will get all rows of table.
DestinationTableData getDestinationTableData(String tableName, long last, int count);
```
  
**DestinationTableData**  
| name | type | description |
| ------ | ------ | ------ | 
| data | `List<Map<String, Object>>` | table data |
| recordTotal | Integer | entire data count |
| last | long | `SELECT ~ FROM (table) LIMIT last, count` |
| count | long | `SELECT ~ FROM (table) LIMIT last, count` |
  
<br>
<br>

## 4. upsert(String tableName)  
```
* Migration From source To destination. 
* creating table, adding columns, updating columns, inserting data, updating data.
* the table must have primary key.
DataMigration upsert(String tableName);
```
  
**DataMigration**  
| name | type | description |
| ------ | ------ | ------ | 
| result | Integer | OK: 1,<br> ERROR_CREATE_TABLE: -99,<br> ERROR_UPDATE_COLUMN: -100,<br> ERROR_INSERT_COLUMN: -101,<br> ERROR_UPSERT_DATA: -102 |
  
<br>
<br>

## 5. getRoutines()
```
* Get All Procedures and Functions From both of DataSources.
Routines getRoutines();
```
  
**Routines**  
| name | type | description |
| ------ | ------ | ------ | 
| newProcedureCount | Integer | |
| newFunctionCount | Integer | |
| updatedProcedureCount | Integer | |
| updatedFunctionCount | Integer | |
| source | `Map<String, List<Routine>>` | Procedures and Functions |
| destination | `Map<String, List<Routine>>` | Procedures and Functions |
  
**Routine**  
| name | type | description |
| ------ | ------ | ------ | 
| name | String | Routine name |
| status | Integer | 1: new, 2: update |
  
<br>
<br>

## 6. LinkedList<TextDiffUtil.Diff> getRoutinesDiffText(String routineName)
```
* Diff Procedure's or Function's Text.
LinkedList<TextDiffUtil.Diff> getRoutinesDiffText(String routineName);
```
  
**TextDiffUtil.Diff**  
| name | type | description |
| ------ | ------ | ------ | 
| operation | Operation | One of: INSERT, DELETE or EQUAL. |
| text | String | The text associated with this diff operation. |
  
<br>
<br>