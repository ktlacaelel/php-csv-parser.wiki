#### Method:getRows

#####  multiple row fetcher

 Extracts a rows in the following fashion
   - all rows if no $range argument is given
   - a range of rows identified by their key
   - if rows in range are not found nothing is retrived instead
   - if no rows were found an empty array is returned

 sample of a csv file "my_cool.csv"

 ```php
   name,age,skill
   john,13,knows magic
   tanaka,8,makes sushi
   jose,5,dances salsa
 ```

 load the library and csv file

 ```php
  require_once 'File/CSV/DataSource.php';
  $csv = new File_CSV_DataSource;
  $csv->load('my_cool.csv');
 ```

 lets dump currently loaded data
 ```php
  var_export($csv->connect());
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

 now get the second and thirdh row

 ```php
  var_export($csv->getRows(array(1, 2)));
 ```

 output

 ```php
  array (
    0 =>
    array (
      0 => 'tanaka',
      1 => '8',
      2 => 'makes sushi',
    ),
    1 =>
    array (
      0 => 'jose',
      1 => '5',
      2 => 'dances salsa',
    ),
  )
 ```

 now lets try something odd and the goodie third row

 ```php
  var_export($csv->getRows(array(9, 2)));
 ```

 output

 ```php
  array (
    0 =>
    array (
      0 => 'jose',
      1 => '5',
      2 => 'dances salsa',
    ),
  )
 ```

1. *Argument* array $range a list of rows to retrive

* *Visibility* public
* *Returns* array
