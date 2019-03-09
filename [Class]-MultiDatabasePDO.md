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
> **$query**<br>The SQL query string to prepare, this can contain placeholders like ':firstname'.<br>
> Returns a new instance of a `MultiDatabasePDOStatement` where you can then bind values, execute and sort/limit the results and query to all databases.