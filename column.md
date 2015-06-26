## Method:column

###  column fetcher

 gets all the data for a specific column identified by $name

 Note $name is the same as the items returned by headers()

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
   var_export($csv->column('name'));
 ```

 the above example outputs something like

 ```php

   array (
     0 => 'john',
     1 => 'tanaka',
     2 => 'jose',
   )

 ```

1. *Argument* string $name the name of the column to fetch

 *Visibility* public
 *Returns* array filled with values of a column
 *Also see* headers(), fillColumn(), appendColumn(), cell(), rows(),
 row(), columnExists()
