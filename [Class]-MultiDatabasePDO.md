Here is the list of all the public functions you can use in the latest version (some public functions are unlisted because they are for use by the main class only).

* The latest version of MultiDatabasePDO [can be found here](https://github.com/WulfGamesYT/MultiDatabasePDO/raw/master/MultiDatabasePDO.php).<br>
* Usage examples and getting started [can be found here](https://github.com/WulfGamesYT/MultiDatabasePDO#getting-started).

## Constructor
```php
public function __construct(array $connectionParamsList)
```
> **$connectionParamsList**<br>An associative array of databases to initially connect to, you must supply a DSN, username and password inside each array item in the associative array itself.

## Function: hasAnyErrors
```php
public function hasAnyErrors() : bool
```
> Returns true if there were any errors connecting to all the databases initially.

## Function: getFailedConnections
```php
public function getFailedConnections() : string
```
> Returns a string containing the list of databases that couldn't connect, this should never be printed out to a page - instead, it should be put in a private error log file.

## Function: prepare
```php
public function prepare(string $query) : MultiDatabasePDOStatement
```
> **$query**<br>The SQL query string to prepare, this can contain placeholders like ':firstname'.

> Returns a new instance of a `MultiDatabasePDOStatement` where you can then bind values, execute and sort/limit the results and query to all databases.

## Function: addPDOAttribute
```php
public function addPDOAttribute(int $attribute, $value)
```
> **$attribute**<br>The PDO attribute, can be [any attribute from here](https://secure.php.net/manual/en/pdo.setattribute.php).

> **$value**<br>The PDO attribute value, can be [any value from here](https://secure.php.net/manual/en/pdo.setattribute.php).

## Function: addPDOAttributes
```php
public function addPDOAttributes(array $items)
```
> **$items**<br>The associative array of attributes and values, for each item in the associative array it will call the `addPDOAttribute` method.

## Function: generateRandomID
```php
public function generateRandomID(string $column, string $table, int $length = 48) : string
```
> **$column**<br>The name of the column in your databases to check the random string against.

> **$table**<br>The name of the table(s) in your databases where you want this random string to be in.

> **$length**<br>The length of the random string, must be a positive integer!

## Function: finishAndClose
```php
public function finishAndClose()
```
> Will close all connections, delete all statements and every returned row.