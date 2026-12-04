First release of Third Place Social Poster: Social Poster inside WordPress.

- The app opens at `/social-poster/` on your site. There's also a Social Poster item in the admin menu.
- Site administrators can use everything. Other users need an admin to tick profiles for them on Social Poster's Users page.
- After activating, the Plugins page shows a line to add to `wp-config.php`. It moves the data key out of the database.
- Scheduled posts and Autopost run from WP-Cron every minute. For posts to go out on time, have the host call `wp-cron.php` every minute.
- Requires PHP 8.1 or newer and WordPress 6.0 or newer.

Video and YouTube aren't in this version yet. This is the first build run on a real WordPress site, so try it on a staging site first.
