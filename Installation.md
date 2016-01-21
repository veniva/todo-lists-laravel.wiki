To install:  
1. Deploy under the web server root. For server requirements please consult with [Laravel installation guide](https://www.laravel.com/docs/5.2/installation)  
2. Scroll to the project's folder and run composer update. Hint: if you dont have installed composer on the remote production server, run it on the local machine and then upload all the files to the remote server. [Visit composer's page for install instructions](https://getcomposer.org/doc/00-intro.md)  
3. Rename .env.example into .env then open it and set the database details. See [Laravel docs.](https://www.laravel.com/docs/5.2/database#introduction) for a list of supported database types. If you want to use SQLite database type, then create a file /database/database.sqlite  
4. From the project's folder open terminal and run the command "php artisan migrate" to populate the database with the necessary tables  
5. Visit the public folder of the application via the browser and make a new registration to start using the application.
6. Create new Todo Lists on the left column, and then create tasks within it.  
  
Visit demo at: http://todo.php-programming.net  
User email:  demo@example.com  
Password: Demo1234