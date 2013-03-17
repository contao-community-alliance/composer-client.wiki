### Howto Install Composer

At the moment there is only the git way available. Please use this tutorial and do not try to modify your installation, it doesn't work if you do.

#### git
```php
cd /path/to/my/project/documentroot
git clone git://github.com/ContaoCommunityAlliance/Composer.git composer/vendor/contao-community-alliance/composer
cd system/modules
ln -s ../../composer/vendor/contao-community-alliance/composer/src/system/modules/\!composer .
cd ../..
```