---->>> Kya-Kya Kiya (Summary)

1. MySQL Container Run kiya: mysql:8.0 image se mysql-local naam ka container start kiya, port 3306 expose kiya, aur volume 
mysql_data
 lagaya taaki data safe rahe.

2. Password Issue Fix kiya: docker inspect se pata chala ki root password root hai (rootpass nahi), phir CLI se login successful hua.

3. GUI Access Setup kiya: Browser me direct port 3306 open nahi hota, isliye Adminer container (port 8080) run kiya aur browser se database access kiya.

4. Tables Create kiye (CLI + GUI dono se):

5. users (CLI + GUI verify)

6. customers (CLI)

orders
 7. (GUI/Adminer se)

8. Data Insert kiya: CLI aur GUI (New item / Save and insert next) dono se entries daali.

9. Data Dekha: CLI (SELECT *) aur GUI (Select data) dono se verify kiya.

10. Backup Liya: mysqldump (CLI) aur Adminer (Export) se .sql backup file download ki.
