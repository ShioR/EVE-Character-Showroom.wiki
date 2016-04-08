**1.** Grab new code;

 * Clone us or download an archived version
    * [Download tar.gz](https://github.com/ShioR/EVE-Character-Showroom/tarball/master)
    * [Download zip](https://github.com/ShioR/EVE-Character-Showroom/zipball/master)  
 * ***Delete `includes/config.php` before replacing your existing config with a blank.***
  
  
**2.** Copypasta the new files over the top of your old ones - *You'll probably want to backup any local changes you've made!*  
  
**3.** Update your MySQL database tables 
  * `install/sql/skillsheet_implants.sql`  
  * `install/sql/skillsheet_reqs.sql`  
  * `install/sql/skillsheet_ships.sql`   
  * `install/sql/skillsheet_skills.sql`   
   
**4.** Delete `install.php` & `install/` directory.  
  
**5.** Re-add any local changes, if it breaks stuff, you're on your own. ;)  
