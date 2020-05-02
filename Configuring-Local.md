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
1. Open a terminal
1. Follow the [Getting Started](https://github.com/BeautiflUK/docs/wiki/Getting-Started) instructions, then return here
1. Open conf/nginx/site.conf.hbs in a text editor
1. Change the root directive from `root   "{{root}}";` to `root   "{{root}}/web";`
1. Restart the site in Local and click "View Site" to open it in a browser

## Setup Debugging

In order to use XDebug for PHP debugging without needing to install browser extensions, do the following:
1. Open conf/php/php.ini.hbs in a text editor
1. Look for the xdebug config properties (they'll be near the end of the file) and paste the following after the existing entries:
```
xdebug.remote_autostart=1
xdebug.var_display_max_depth=5
xdebug.var_display_max_children=256
xdebug.var_display_max_data=1024
```

### VS Code Configuration
1. Install the [PHP Debug](https://marketplace.visualstudio.com/items?itemName=felixfbecker.php-debug) extension in VS Code
1. Create the configuration either in the workspace (by creating .vscode/launch.json in the project root) or more conveniently, by editing the application-level settings under View > Command Palette... > Debug: Open launch.json
1. Add the following:
```
"launch": {
    "version": "0.2.0",
    "configurations": [
        {
            "name": "Listen for XDebug",
            "log": false,
            "type": "php",
            "request": "launch",
            "port": 9000,
            /*"pathMappings": {
                "/app/public": "${workspaceRoot}"
            },*/
            "xdebugSettings": {
                "max_children": 128,
                "max_data": 1024,
                "max_depth": 3,
                "show_hidden": 1
            }
        }
    ]
}
``` 

## Gotchas

Local expects a standard WordPress file structure and so certain things will break in the interface for a Bedrock-based site:

1. The WordPress version won't be displayed in the Overview tab
1. The Database details won't be displayed in the Database tab
1. The "Admin" button in the GUI which normally opens the admin panel will open the wrong URL. To fix this, open conf/nginx/site.conf.hbs in a text editor and paste the following after the "WordPress Rules" block (near the top of the file):
`rewrite ^/(wp-admin.*)$ $scheme://$http_host/wp/$1 permanent;`