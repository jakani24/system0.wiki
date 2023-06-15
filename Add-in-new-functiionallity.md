# Add a new .php file

System0 makes it easy to add new functionality by just adding a php file.<br>
Important is that you add the following lines at the beginning:<br>
```php
<?php
// Initialize the session
session_start();
include "/var/www/html/system0/html/php/login/v3/waf/waf.php";
// Check if the user is logged in, if not then redirect him to login page
if(!isset($_SESSION["loggedin"]) || $_SESSION["loggedin"] !== true){
    header("location: login.php");
    exit;
}
?>
```
```html

<!DOCTYPE html>
<html>
<head>
  <title>Account settings</title>
</head>
<?php $color=$_SESSION["color"]; ?>
<?php echo(" <body style='background-color:$color'> ");?>

    <script src="/system0/html/php/login/v3/js/load_page.js"></script>
    <script>
    function load_user()
    {
        $(document).ready(function(){
        $('#content').load("/system0/html/php/login/v3/html/user_page.html");
        });
    }
    function load_admin()
    {
        $(document).ready(function(){
        $('#content').load("/system0/html/php/login/v3/html/admin_page.html");
        });
    }
    </script>
</html>
```

```php
    <?php
        $username=$_SESSION["username"];
        $role=$_SESSION["role"];
        if($role=="user")
        {
            echo "<script type='text/javascript' >load_user()</script>";
        }
        if($role=="admin")
        {
            echo "<script type='text/javascript' >load_admin()</script>";
        }
    ?>
```
```html
<div id="content"></div>
```

This code ensures that the user login is handeled, the waf is activated and the correct options for the user are displayed.<br>
After this lines, which are at the top of every file you  can add any code you like. No matter what.<br>

If you want to communicate with the sql database, you can `include "config.php"` after including config.php you can connect to the db via `$stmt = mysqli_prepare($link, $sql);` where $sql is your sql query string.<br>
After preparing the sql statement you can execute the sql query with this command: `mysqli_stmt_execute($stmt);`<br>