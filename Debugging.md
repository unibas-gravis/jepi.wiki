# Debugging

## php
Eclipse with the php-plugin seems to work well together with xdebug. The xdebug needs first to be installed on the server and then the php.ini need to be configured. Google should solve issues for installing and initial debugging.

Do not forget the initial parameters for the ilias login homepage when specifying the initial page in eclipse.


## java script
use firefox developer console and change the used javascript libraries to their not minified versions in

```
#!bash
ilias/Services/jQuery/classesclass.iljQueryUtil.php
```


