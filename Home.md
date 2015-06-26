
Simple data access object for csv files in php5.

* by Kazuyoshi Tlacaelel. 

Some features:

##### Cells

1. [[fillCell]] _cell value filler_
1. [[getCell]] _cell fetcher_
1. [[hasCell]] _checks if a coordinate is valid_

##### Headers

1. [[countHeaders]] _header counter_
1. [[createHeaders]] _header creator_
1. [[getHeaders]] _header fetcher_
1. [[setHeaders]] _header injector_

##### Columns

1. [[appendColumn]] _column appender_
1. [[fillColumn]] _collumn data injector_
1. [[getColumn]] _column fetcher_
1. [[hasColumn]] _column existance checker_
1. [[removeColumn]] _column remover_
1. [[walkColumn]] _column walker_

##### Must see

1. [construct] data load initialize
1. [[connect]] _header and row relationship builder_
1. [[getRawArray]] _raw data as array_
1. [[isSymmetric]] _data length/symmetry checker_
1. [[load]] _csv file loader_
1. [[settings]] _settings alterator_
1. [[symmetrize]] _all rows length equalizer_
1. [[walkGrid]] _grid walker_

##### Rows

1. [[appendRow]] _row appender_
1. [[countRows]] _row counter_
1. [[fillRow]] _fillRow_
1. [[getAsymmetricRows]] _asymmetric data fetcher_
1. [[getRow]] _row fetcher_
1. [[getRows]] _multiple row fetcher_
1. [[hasRow]] _row existance checker_
1. [[removeRow]] _row remover_
1. [[walkRow]] _row walker_

##### Future work

1. columns (gets a range of columns)
1. export (gets altered data as a csv string)
1. url parsing
1. grepColumn scans a column using a callback function
1. grepRow scans a column using a callback function
1. grepGrid scans the whole dataset using a callback function 

##### Using the package

 csv file

```csv
name,age,skill
john,13,knows magic
tanaka,8,makes sushi
jose,5,dances salsa
```

php file

```php
<?php

require_once 'File/CSV/DataSource.php';

$csv = new File_CSV_DataSource;
$csv->load('my_cool.csv');
var_export($csv->connect());

?>
```

output

```php
array (
  0 =>
  array (
    'name' => 'john',
    'age' => '13',
    'skill' => 'knows magic',
  ),
  1 =>
  array (
    'name' => 'tanaka',
    'age' => '8',
    'skill' => 'makes sushi',
  ),
  2 =>
  array (
    'name' => 'jose',
    'age' => '5',
    'skill' => 'dances salsa',
  ),
)
```
