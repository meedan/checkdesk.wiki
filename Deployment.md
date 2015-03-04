## Docker deployment
## Server configuration
## Installation
Checkdesk installation is similar to a [standard Drupal installation](https://drupal.org/documentation/install), with minor twists:

1. Create a blank MySQL database, e.g. `checkdesk` and grant all permissions to some user, e.g. `'checkdesk'@'localhost'`.
2. Create a `/drupal/sites/default` folder and `/drupal/sites/default/files` subfolder.
3. Copy `/config/settings.php` to `/drupal/sites/default`.
4. Create a new file `settings.local.php` in `/drupal/sites/default` where you enter your database configuration, e.g.:

        <?php

        $databases['default']['default'] = array(
          'driver'   => 'mysql',
          'database' => 'checkdesk',
          'username' => 'checkdesk',
          'password' => '',
          'host'     => 'localhost',
          'prefix'   => '',
        );

5. You're now ready to run the Drupal installer by navigating to /install.php on your website (e.g. http://example.com/install.php). Choose the **Checkdesk** installation profile. During installation, you will be asked to configure a few Web services:

* [Embedly](http://embed.ly/), a service that renders links into embeddable HTML components using oEmbed. Sign up for a free account and copy your account's **API Key** to the corresponding form field.
* Twitter, to allow logging in through Twitter. To fill in:
  * Create a new Twitter application 
  * Set the **Callback URL** is set to `http://<checkdesk.domain.name>/twitter/oauth`
  * Set the **Access level** to `Read-only`
  * Turn ON the option **Allow this application to be used to Sign in with Twitter**
  * Once the application is saved, copy the **API key** and **API secret** to the corresponding form fields
* Facebook, to allow logging in through Facebook. To fill in:
  * Create a new Facebook application
  * Add a **Website** Platform
  * Set the **Site URL** to `http://<checkdesk.domain.name>`
  * Turn ON **Advanced >> Client OAuth Login** and **Embedded browser OAuth Login**
  * Once the application is saved, copy the **App ID** and **App Secret** to the corresponding form fields

## Multisite support
## Media embedding
## Social Web integration
## Email notifications
## Analytics
## Caching
## Multilingual support
