# Playing with Timestamp

## Changing the timestamp is an important part in creating a table. Having the right format is important not only for querying but also for optimization. The most common practice for timestamp format is `yyyy-MM-dd HH:mm:ss`



```sql
-- Create a Table that have  `MM/DD/YYYY HH:mm:ss AM/PM` timestamp column format
CREATE TABLE Timestamp_Coversion (
    timestamp VARCHAR(50)
);

INSERT INTO Timestamp_Coversion (timestamp) VALUES 
    ('7/12/2023 7:03:00 AM'),
    ('7/12/2023 8:03:00 AM'),
    ('7/12/2023 8:03:00 AM');
```
| Timestamp                |
| ------------------------ |
| 7/12/2023 7:03:00 AM     |
| 7/12/2023 8:03:00 AM     |
| 7/12/2023 8:03:00 AM     |

## Timestamp Conversion
#
### Step 1: Convert timestamp string to Unix timestamp 
#### Why Unix Timestamp Format
* **Standardization**: Converting to a Unix timestamp can serve as a standard format for timestamps that might be received in different formats. By converting them to a common format (Unix timestamp), you ensure consistency and simplify subsequent operations
```sql
-- Unix format convertion
SELECT from_unixtime(unix_timestamp(TimeStamp, 'MM/dd/yyyy hh:mm:ss aa'), 'yyyy-MM-dd HH:mm:ss') as Unix_timestamp 
FROM Timestamp_Coversion;
```
| Unix_timestamp  
| ---------------  |
| 1689145380       |
| 1689148980       |
| 1689148980       |


### Step 2: Convert Unix timestamp to string in the specified format
#### By formatting the column to `yyyy-MM-dd HH:mm:ss` user can query the timestmap in ASC/DESC order
```sql
-- yyyy-MM-dd HH:mm:ss desired format
SELECT from_unixtime(unix_timestamp(TimeStamp, 'MM/dd/yyyy hh:mm:ss aa'), 'yyyy-MM-dd HH:mm:ss') as Unix_timestamp from Timestamp_Coversion;
```
| Unix_timestamp        |
| --------------------- |
| 2023-07-12 07:03:00   |
| 2023-07-12 08:03:00   |
| 2023-07-12 08:03:00   |
### Step 3: Convert the string representation of a timestamp to timestamp data type
```sql
--Change to timestamp datatype
select to_timestamp(from_unixtime(unix_timestamp(TimeStamp, 'MM/dd/yyyy hh:mm:ss aa'), 'yyyy-MM-dd HH:mm:ss')) as timestamp_format from Timestamp_Coversion;
```
| timestamp_format                  |
| ---------------------------------- |
| 2023-07-12T07:03:00.000+0000      |
| 2023-07-12T08:03:00.000+0000      |
| 2023-07-12T08:03:00.000+0000      |

## Final Table  :
### We can create new table from the source table with the adjusted timestamp format from  [Step 3](https://github.com/clonex33/SQL/wiki/SQL-Timestmap-Coversion#step-3-convert-the-string-representation-of-a-timestamp-to-timestamp-data-type)
```sql 
--Final timestamp formated Table for DS/DA to use
CREATE TABLE Final_table AS
SELECT
    to_timestamp(to_timestamp(from_unixtime(unix_timestamp(TimeStamp, 'MM/dd/yyyy hh:mm:ss aa'), 'yyyy-MM-dd HH:mm:ss'))) AS TimeStamp
FROM
    Timestamp_Coversion;
 ;