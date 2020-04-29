Instructions to configure the recommended Local environment for running and developing the Beautifl project locally.

## Steps

1. Open Local
1. Click the "+" icon to create a new site
    1. On the "What's your site's name?" screen, enter "beautifl"
    1. On the "Choose your environment" screen, select "Custom" and choose PHP 7.3.5, MySQL 5.7.28
    1. On the "Setup WordPress" screen, enter any username and password (they'll be overwritten later)
    1. Wait for the site to be provisioned (you may be requested to authorise in order for Local to complete the setup)
1. Stop the site
1. Click the arrow besides the site path (e.g. "/Users/gary/Sites/beautifl") at the top to open it in Finder/Explorer (all paths below are relative to this one)
1. Open app/public and delete the contents
1. Open a terminal in app/public and clone the repository, e.g. `git clone [repo url] .`
1. Run `composer update` and wait for it to finish updating
1. Copy .env.example to .env
1. Open the .env file in a text editor and set the correct path for the PHP debugging log
1. Open https://roots.io/salts.html in a browser and copy the generated salts (in "Env format") over the defaults
1. Open the database in your preferred GUI
    1. Choose "Local socket/pipe" (or equivalent) as the connection method
    1. Copy the "Socket" connection string from the Database tab in Local into the "Socket/Pipe Path" field
    1. Enter "local" as the database name
    1. Enter "root" for both the username and password
1. Unzip the database backup you've been provided with and import it into the local database
1. Restart the site in Local and click "View Site" to open it in a browser

## Optional

In order to use XDebug for PHP debugging without needing to install browser extensions, do the following:
1. Open conf/php/php.ini.hbs in a text editor
1. Look for the xdebug config properties (they'll be near the end of the file) and paste the following after the existing entries:
```
xdebug.remote_autostart=1
xdebug.var_display_max_depth=5
xdebug.var_display_max_children=256
xdebug.var_display_max_data=1024
```

## Gotchas

Local expects a standard WordPress file structure and so certain things will break in the interface for a Bedrock-based site:

1. The WordPress version won't be displayed in the Overview tab
1. The Database details won't be displayed in the Database tab
1. The "Admin" button in the GUI which normally opens the admin panel will open the wrong URL. To fix this, open conf/nginx/site.conf.hbs in a text editor and paste the following after the "WordPress Rules" block (near the top of the file):
`rewrite ^/(wp-admin.*)$ $scheme://$http_host/wp/$1 permanent;`