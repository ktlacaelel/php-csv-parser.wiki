## Method:injectHeaders

###  header injector

 uses a $list array filled with strings to fill headers to be
 used by this object.

 Note: that given $list must match the length of all rows and
 this must be symmetric.

1. *Argument* array $list a collection of names to use as headers,
 check your database engine for column-name conventions.

 *Visibility* public
 *Returns* boolean fails if data is not symmetric
 *Also see* symmetric(), asymmetry()
