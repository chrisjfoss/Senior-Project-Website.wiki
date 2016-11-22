# Setting Up A Local Server #

1. Make sure your local repository is up to date with develop

2. https://www.mamp.info/en/downloads/

3. Install Mamp
   - Uncheck Mamp Pro

4. Open cmd with admin privileges

5. Navigate to the MAMPS folder and go to the htdocs (in cmd)

6. mklink \j fmquizzing target, where target is the absolute path to your local repository
   - Alternatively, you can place your local repository in the MAMPS/htdocs folder and it will work just as well

7. Run Mamp

8. Go to preferences, and navigate to the web server tab and click "select".  

9. Navigate to the public folder in your craft code. e.g. C:\MAMP\htdocs\fmquizzing\craft\public and set it as the 
document root.
    - You can change the document root from the MAMP settings panel

10. In the browser, go to localhost/phpMyAdmin and click on Databases

11. Create a new database, named fmquizzi_database

12. Go to localhost/fmquizzing/craft/public/index.php/admin and follow the steps to set up craft

13. go to localhost/fmquizzing/craft/public/ and the site should pop up
