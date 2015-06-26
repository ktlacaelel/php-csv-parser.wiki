## Method:columnExists

###  column existance checker

 checks if a column exists, columns are identified by their
 header name.

 sample of a csv file "my_cool.csv"

 ```php
   name,age,skill
   john,13,knows magic
   tanaka,8,makes sushi
   jose,5,dances salsa
 ```

 php implementation

 ```php
   $csv = new File_CSV_Get;
   $csv->uses('my_cool.csv');
   $headers = $csv->headers();
 ```

 now lets check if the columns exist

 ```php
   var_export($csv->columnExists($headers[0]));    // true
   var_export($csv->columnExists('age'));          // true
   var_export($csv->columnExists('I dont exist')); // false
 ```

1. *Argument* string $string an item returned by headers()

 *Visibility* public
 *Returns* boolean
 *Also see* headers()
