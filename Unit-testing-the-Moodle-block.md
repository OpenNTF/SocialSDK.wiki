 **Note: ** You must have PHPUnit installed before proceeding.

1. Create a new database: moodle_unit_testing
2. Edit /etc/apache2/sites-available/default-ssl and insert the following:
 	> Alias /moodle-unit-testing "/path/to/moodle/moodle-unit-testing/"
>  	<Directory /path/to/moodle/moodle-unit-testing/>
>  		Options Indexes FollowSymLinks MultiViews
>  		AllowOverride None
>  		Order allow,deny
>  		allow from all
>  	</Directory>
3. Restart apache using **sudo service apache2 restart**
4. Install a new moodle instance by navigating your browser to: https://localhost/moodle-unit-testing. Configure it to use the database created in step 1.
5. Install the ibmsbt block
6. Go to moodle-unit-testing/blocks/ibmsbt/tests
7. To run the unit tests, use the following command: **phpunit --coverage-html ./report *_test.php **