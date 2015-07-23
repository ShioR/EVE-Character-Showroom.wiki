_**Note:** `Please do not install this in a directory (http://example.com/evecs). Instead, use a sub-domain (http://evecs.example.com) or a new domain (http://example.com)`_    
  
*Installing locally?* [See here](https://github.com/ShioR/EVE-Character-Showroom/wiki/'local'-installation) 

### Getting the source
   
Source code can be obtained via two methods;

 * Archived versions
   * [Download tar.gz](https://github.com/ShioR/EVE-Character-Showroom/tarball/master)
   * [Download zip](https://github.com/ShioR/EVE-Character-Showroom/zipball/master)

 * Clone 
   * [GitHub for Mac](github-mac://openRepo/https://github.com/ShioR/EVE-Character-Showroom) 
   * [GitHub for Windows](github-windows://openRepo/https://github.com/ShioR/EVE-Character-Showroom)


### Create a MySQL Database    

Use whatever you normally would to create a new database, obviously make a note of the database name, username and the password you used since you'll be needing them shortly.  
_Versions before 5.5 are no longer supported and may not work with some of the functions._


### Installation  
  
 * Navigate to `yoursite.com/install/install.php` and follow the instructions on screen. This will guide you through the initial setup, edit the `config.php` file, add the tables and data to the MySQL database and add the first characters to the database.  
    
 **Note:**
_If you receive this error - `Fatal error: Smarty error: unable to write to $compile_dir` you need to set the permissions on the folder to **777**._

 * Open up `includes/config.php` with a text editor and check through the database connection details and check your domain has a trailing slash!  
  
* That _should_ be it. Visit `http://yoursite.com` and have a look around!
   

### Cron job setup  

**Please speak to me first! You need to modify the core files!**