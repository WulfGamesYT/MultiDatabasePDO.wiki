Here is the list of all the functions in the latest version.<br>
**WARNING:** Some functions might not be available/work differently in older versions.

## Constructor
```php
public function __construct(array $pdoDatabases, string $query)
```
> **$pdoDatabases**<br>The array of PDO connections for each prepared statement to be run with.

> **$query**<br>The SQL query 

> **PLEASE NOTE:** You won't need to use `new MultiDatabasePDOStatement()` in your code, instead can use the `prepare` method in the `MultiDatabasePDO` class which will return a new instance of this `MultiDatabasePDOStatement` class.

## Function: bindValue
```php
public function bindValue($nameOrNumber, $value)
```
> **$nameOrNumber**<br>The name or number of the placeholder (must precede with a colon ':' if using a string placeholder).

> **$value**<br>The variable or value to pass to the placeholder.

## Function: bindValues
```php
public function bindValues(array $items)
```
> **$items**<br>The associative array of placeholders and values, for each item in the associative array it will call the `bindValue` method.

## Function: execute
```php
public function execute(bool $insertMode = false, string $table = "") : bool
```
> **$insertMode**<br>Whether or not you are running an `INSERT` query. If you're not inserting data don't pass any parameters into this method.

> **$table **<br>If `$insertMode` is set to true, you will need to supply the name of the table you are inserting data into. Never trust user input as SQL injection can occur here!

> Returns true if all the queries to each database table were successful.

## Function: rowCount
```php
public function rowCount() : int
```
> Returns the amount of rows there are currently from the prepared statements.

## Function: getAllRows
```php
public function getAllRows() : array
```
> Fetches all the current rows.

## Function: getNextRow
```php
public function getNextRow() : ?array
```
> Returns the next row from the prepared statements, if there isn't another row it will return `null`.

## Function: limitTo
```php
public function limitTo(int $limit, int $offset = 0)
```
> **$limit**<br>The amount of rows you want. If you pass in `-1` then it will return all rows (or `PHP_INT_MAX`).

> **$offset**<br>The optional offset, for example passing in `2` will remove the first two rows.

## Function: sortBy
```php
public function sortBy(string $column, string $direction)
```
> **$column**<br>The name of the column in your table(s) that you want to sort by.

> **$direction**<br>The order you want your results (numbers or strings/objects) to be ordered by, must be either `ASC` or `DESC`.