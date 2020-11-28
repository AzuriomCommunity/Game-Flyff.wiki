### Database
- [Change SQL Server Authentication to mixe](https://www.google.com/search?q=Change+SQL+Server+Authentication+Mode) and restart the SQL Server
- Create a user with a password and replace "MyNewAdminUser" and "abcd"

```sql
USE [master];
GO
CREATE LOGIN MyNewAdminUser 
    WITH PASSWORD    = N'abcd',
    CHECK_POLICY     = OFF,
    DEFAULT_LANGUAGE = us_english,
    CHECK_EXPIRATION = OFF;
GO
EXEC sp_addsrvrolemember 
    @loginame = N'MyNewAdminUser', 
    @rolename = N'sysadmin';
```
- Download php extensions : [sqlsrv](https://pecl.php.net/package/sqlsrv/5.8.1/windows) and [pdo_sqlsrv](https://pecl.php.net/package/pdo_sqlsrv/5.8.1/windows) to place the .dll in the extension folder of your php (ext). 

#### Becarefull about the x64 and x86 part, if you need thread safe or not and make sure they are enabled in the php.ini (if you don't know take thread safe)

### CMS
- Download the CMS : [https://azuriom.com/en/download](https://azuriom.com/en/download)
- Unzip the files in your webserver then go to `my-site.com/install.php`
- When it asks you which game to install click minecraft (don't worry we will change that later)
- Follow the steps

Once the CMS is up and running we will edit the file `.env` If you don't see it in your web root folder make sure to show hidden files.

- Find `AZURIOM_GAME` and change it to `AZURIOM_GAME=flyff`
- Paste this in the same file and change accordingly

```
SQLSRV_HOST=DESKTOP-Q3GD80N
SQLSRV_PORT=
SQLSRV_USERNAME=MyNewAdminUser
SQLSRV_PASSWORD=abcd
```
 
### Flyff plugin
- Login into your website, then go to the admin panel
- In the plugin section, search for Flyff, download and enable the plugin.
- Now go to the Servers section (left menu in admin panel) and add a Flyff server (default port for WorldServer is 29000)