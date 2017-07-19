### Installing
Installation is extremely simple. Just copy the files and folders in the Framework directory into your root directory. Although you may copy these files to any location, this documentation is based on the root directory.

#### Prerequisites
##### PHP 5.4, 5.5, 5.6, 7.0 or greater
* bcmath
* bz2
* curl
* date
* dom
* ereg
* exif
* gd
* mbstring
* mcrypt
* session
* xml
* xmlreader
* xmlrpc
* xmlwriter
* zip
* zlib

#### Folder Paths
/bin/ - This folder contains the config and fw files
/etc/ - This folder contains the plugins, components, and modules
/install/ - This folder will be deleted once installed
/system/ - This folder contains system used files, such as logs, tmp, upload, and other self created files and folders

#### Activating the Framework
Simply add to your index.php:
```PHP
require("bin/fw.php");
```

If you would like to have the framework accessible to your entire PHP application, use the auto_prepend_file to your php.ini

{{console}}