### Installation on your local network

Installation is the same as on a domain on a hosted service, but you probably don't have a local domain setup for local use. You may have a xAMP stack running on your PC or on your NAS however.  

Let's say you want to install onto your NAS/server but you only have the one IP assigned and you already have something running on the root  `192.168.1.66/`. This is a problem because as you may have seen in the main [installation](https://github.com/ShioR/EVE-Character-Showroom/wiki/Installation) page you cannot run this in a folder other than the root, and since you probably don't have a domain locally sub domains are also out of the question.   

**Wait! Don't give up yet!**   
We can use a Apache virtual hosts to run this under a different port!  
   
**`Note: You probably want to give whichever device that is hosting your server a static IP address.`**    
   
**1. Find your `httpd.conf`**    
If you have a NAS system, this should be editable from within the UI, most likely in the Webserver area.   
If you've installed Apache via a package (WAMP etc) it's probably got a UI or something. ¯\(°_o)/¯   
If you've installed on a unix based system, it's probably in `/etc/httpd/conf`.   
   
**2. Make a backup of it!**   
I'm not responsible if you don't.   
   
**3. Locate `Listen 80`**   
You'll want to duplicate this line, and then change this to `Listen 8080`. 8080 is a good port to use since it is a http alternate port and easy to remember.   
   
**4. Locate `NameVirtualHost *:80`**  
Duplicate this and as before, change to 8080. `NameVirtualHost *:8080`.   
   
**5. Edit your `<VirtualHost *:8080>` config**   
This _should_ be commented out by default and at the bottom of the `httpd.conf`.   
```   
<VirtualHost *:8080>
    ServerName 10.13.37.10
    DocumentRoot /var/www/ecs
    ErrorLog /var/www/ecs/error_log
</VirtualHost>   
```   
In this example, we see IP to connect with, the DocumentRoot and where to create an ErrorLog. You only need to specify the ServerName and DocumentRoot. Most Apache directives can however be placed in a VirtualHost configuration. For more information, please see the offical [documentation](http://httpd.apache.org/docs/2.2/vhosts/).   
   
**6. Save the configuration**  
Make sure it is called `httpd.conf` and that your backup is ready to go, just in case.  
   
**7. Restart Apache**   
NAS? Should be in the web UI.   
xAMP? Probably in the UI.   
Debian/Ubuntu based distro `sudo service apache2 restart`.   
RHEL/CentOS based distro `sudo service httpd restart`.   
   
**8. Test it!**   
Open up your browser and navigate to your IP:PORT combination, you'll probably see an Apache error page, but that's good news, Apache is listening on the right port and serving content back!   
   
**9. Proceed with installation**   
[Installation 'guide'](https://github.com/ShioR/EVE-Character-Showroom/wiki/Installation).
