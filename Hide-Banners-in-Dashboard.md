### Method 1 - Directly edit the file
Test
Edit ExtensinStore.js

```bash
vim modules/ExtensionStore/ExtensionStore.js
```

find

```javascript
var instance = new ExtensionStore_ExtensionStore_Js();
instance.registerEvents();
```
modify as:

```javascript
var instance = new ExtensionStore_ExtensionStore_Js();
//instance.registerEvents();
```
### Method 2 - Create module file

Create a file BannerRemover.php in the root of vtiger installation and add the following code

```php
<?php
include_once 'vtlib/Vtiger/Module.php';

$moduleInstance = Vtiger_Module::getInstance('ExtensionStore');
    if ($moduleInstance) 
        $moduleInstance->deleteLink('HEADERSCRIPT','ExtensionStoreCommonHeaderScript');
        echo "OK, ads banner removed !";
?>
```
Save and exit. Then make give the permissions

```bash
sudo chown www-data:www-data BannerRemover.php
```
Then run it by going to yourvtigerdomain/BannerRemover

### Method 3 - Download VGSHideBanners-V2.0

Download and install the module VGSHideBanners

https://sourceforge.net/projects/vgshidebannersads/files/latest/download
