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