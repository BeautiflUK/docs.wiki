Beautifl development takes place in local developement environments. The exact steps for initialising your site will depend on your platform of choice (we recommend [Local](https://localwp.com) — see the [configuration guide](https://github.com/BeautiflUK/docs/wiki/Configuring-Local)), but regardless of your setup, the following steps are required:

1. `cd` to your site root folder and clone the repository, e.g. `git clone [repo url] .`
1. Run `composer install` and wait for it to finish updating
1. Copy .env.example to .env
1. Open the .env file in a text editor and set the correct path for the PHP debugging log
1. Open https://roots.io/salts.html in a browser and copy the generated salts (in "Env format") over the defaults
1. Open the database in your preferred MySQL client
    1. Choose "Local socket/pipe" (or equivalent) as the connection method
    1. Copy the "Socket" connection string from the Database tab in Local into the "Socket/Pipe Path" field
    1. Enter "local" as the database name
    1. Enter "root" for both the username and password
1. Unzip the database backup you've been provided with and import it into the local database