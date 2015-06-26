#### Method:settings

#####  settings alterator

 lets you define different settings for scanning

 Given array will override the internal settings

 ```php
  $settings = array(
      'delimiter' => ',',
      'eol' => ";",
      'length' => 999999,
      'escape' => '"'
  );
 ```

1. *Argument* mixed $array containing settings to use

* *Visibility* public
* *Returns* boolean true if changes where applyed successfully
* *Also see* $settings
