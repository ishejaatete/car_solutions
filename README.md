# Car Solutions: Car Rental, Sales and Driver Services (WordPress)

Built with WordPress, Astra and Elementor (Super Blank starter).

## What is in this repository
- `database/wordpress_db.sql`: pages, menus, Elementor designs and settings
- `wp-content/uploads/`: images and logo

## Restore the site
1. Install Apache, PHP and MySQL, and download WordPress from wordpress.org.
2. Create the database and user, then import:
   `mysql -u wp_user -p wordpress_db < database/wordpress_db.sql`
3. Copy `wp-content/uploads/` into your WordPress `wp-content/` folder.
4. Create `wp-config.php` from `wp-config-sample.php` with your database details.
5. Install and activate Astra, Elementor and Super Blank.
6. Visit http://localhost/wordpress
