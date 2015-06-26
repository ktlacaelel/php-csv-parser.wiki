## Method:coordinateable

###  checks if a coordinate is valid

 sample of a csv file "my_cool.csv"

 ```php
   name,age,skill
   john,13,knows magic
   tanaka,8,makes sushi
   jose,5,dances salsa
 ```

 load the csv file

 ```php
   $csv = new File_CSV_Get;
   var_export($csv->uses('my_cool.csv'));   // true if file is
                                            // loaded
 ```

 find out if a coordinate is valid

 ```php
   var_export($csv->coordinateable(99, 3)); // false
 ```

 check again for a know valid coordinate and grab that cell

 ```php
   var_export($csv->coordinateable(1, 1));  // true
   var_export($csv->cell(1, 1));            // '8'
 ```

1. *Argument* mixed $x the row to fetch
1. *Argument* mixed $y the column to fetch

 *Visibility* public
 *Returns* void
