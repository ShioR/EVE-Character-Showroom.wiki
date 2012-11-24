**_Note_**   
_Please do not install this in a directory (http://example.com/evecs). Instead, use a sub-domain (http://evecs.example.com) or a new domain (http://example.com)_

### Getting the source
   
Source code can be obtained via two methods, downloading an archived version is more than likely easier though.

 * Archived versions
   * [Download tar.gz](https://github.com/ShioR/EVE-Character-Showroom/tarball/master)
   * [Download zip](https://github.com/ShioR/EVE-Character-Showroom/zipball/master)


### Create a MySQL Database    

Use whatever you normally would to create a new database for use to use, obviously make a note of the name and the password you choose since you'll be needing them shortly.


### Install.php   

 * Navigate to yoursite.com/install.php and follow the instructions on screen. This will guide you through the initial setup, edit the eveconfig.php file, add data to the MySQL database and add the first characters to the database.
 * Open up eveconfig/eveconfig.php with a text editor and check through the database connection details and check your domain has a trailing slash!
 * Also check line 50 `define('_XMLPATH', '/path/to/cron/cache/folder');` to make sure that the path is correct for the cron jobs. This must be the full path, e.g. /home/User/xmlcache. _Try to keep this away from public eyes since it contains raw XML files from the EVE API. Above your webroot folder will normally be fine._
   

### Cron job setup
If using the cron version you'll need to setup these to run automatically. These are found in the 'cron/' folder and should all be given '755' permissions so that they can be executed.

An example of what to place in the 'command' section of the cpanel interface, which might work for other control panels is below.


`php /home/user/public_html/cron/cronName.php`

These should be run once per hour.