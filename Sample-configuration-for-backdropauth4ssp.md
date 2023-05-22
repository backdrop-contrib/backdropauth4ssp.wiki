# Introduction
This example setup provides an illustration of one of the ways to use [backdropauth4ssp](https://github.com/backdrop-contrib/backdropauth4ssp) (this module), the [SimpleSAMLphp library](https://simplesamlphp.org), and the [backdropauth](https://github.com/argiepiano/simplesamlphp-module-backdropauth) SimpleSAMLphp module to transform a Backdrop site into an SimpleSAML Identity Provider. 

In this tutorial we will:
- Make the Backdrop site `https://idp.example.localhost` into an SAML Identity Provider (IdP). This site will provide user authentication for the SP site below
- Make the Backdrop site `https://sp.example.localhost` into a Service Provider (SP). Users of this site will be authenticated in the IdP site above

# Requirements
This tutorial uses:
- A Mac computer and MAMP Pro to provide an Apache server and Virtual Hosts. Note that this can also be done with other servers and hosts, including shared hosting accounts
- The latest version of Backdrop CMS version 1
- This module, [backdropauth4ssp](https://github.com/backdrop-contrib/backdropauth4ssp)
- The [SimpleSAMLphp library](https://simplesamlphp.org). Please NOTE: we will be using [version 1.19.8](https://github.com/simplesamlphp/simplesamlphp/releases/tag/v1.19.8). To date, this is the only version that has been tested with this particular Backdrop module
- The SimpleSAML module[backdropauth](https://github.com/argiepiano/simplesamlphp-module-backdropauth)
- The Backdrop CMS contrib module [simplesamlphp_auth](https://github.com/backdrop-contrib/simplesamlphp_auth). This module will be used by the Service Provider site to authenticate users using the IdP site

## Important caveat
This tutorial will use two separate sites hosted separately in two Virtual Hosts in the same machine. Each site has its own Backdrop codebase (not shared). However, the SimpleSAMLphp library IS shared between the two sites. I have not yet tested creating this setup in two different physical servers, or storing the SimpleSAMLphp library in two different locations in one machine.

# Setting up the sites
1. Download and move the Backdrop codebase into two different folders. Let's call those folders `idp` for the site that will provide authentication, and `sp` for the site that will be used as service provider.
2. Using MAMP Pro, create the two hosts:
  - `idp.example.localhost` pointing at the folder `idp`
  - `sp.example.localhost` pointing at the folder `sp`
3. In MAMP Pro, enable SSL for each site, in the tab SSL and restart the server
<img width="606" alt="Screen Shot 2023-05-21 at 7 04 35 PM" src="https://github.com/backdrop-contrib/backdropauth4ssp/assets/9938978/3e4c6c1b-8790-4374-bd67-95496fec7b60">

Once you enable SSL for the sites, in my particular MAMP configuration they become available under port 8890, as in `https://idp.example.localhost:8890`.

If you want to avoid the annoying nagging from Chrome or Safari about the self-signed SSL certificates not being trustworthy, take a look at [this great tutorial](https://www.mrtechnique.com/how-to-set-up-self-signed-ssl-certificate-mamp-pro-apple-computer/).

4. Go through with the installation of Backdrop by going to `https://idp.example.localhost:8890/core/install.php` and `https://sp.example.localhost:8890/core/install.php`

At this point you should have to "vanilla" installations of Backdrop, accessible through secure SSL connections.

# Installing and configuring the SimpleSAMLphp library

1. Download [version 1.19.8](https://github.com/simplesamlphp/simplesamlphp/releases/tag/v1.19.8) of the SimpleSAMLphp library 
2. Unzip it, rename the folder into `simplesamlphp` and move it somewhere in your disk. In my particular setup, I moved it to the `~/sites/localhost/` folder, meaning that the library "lives" at the same level of my `idp` and `sp` folders that contain the sites' codebase. But this is really not necessary. So, the whole library is located under `~/sites/localhost/simplesamlphp/`
3. Download and unzip the [backdropauth](https://github.com/argiepiano/simplesamlphp-module-backdropauth) SimpleSAMLphp module. Rename the folder into `backdropauth` and move it inside `simplesamlphp/modules`. There are 15 or 20 other modules there. Leave them untouched. The full path for the module in my particular setup is `~/sites/localhost/simplesamlphp/modules/backdropauth`
4. Create a database for the SimpleSAMLphp installation. In my setup, I called it `simplesaml`. This is where SimpleSAMLphp will store session information. 
5. Edit `simplesamlphp/config/config.php` as follows: 

```php
    'secretsalt' => 'AVeryLongString',
...
    'auth.adminpassword' => 'SomeStrongPassword',
... 
    'enable.saml20-idp' => true, // We will be using SAML 2.0 standard for authentication.
...
    'module.enable' => [
         'exampleauth' => false,
         'core' => true,
         'saml' => true,
         'backdropauth' => true, // Enable the SimpleSAMLphp module. 
     ],
...
    'store.type' => 'sql', // IMPORTANT! We cannot use `phpsession` as this will collide with Backdrop's use of `phpsession`
    'store.sql.dsn' => 'mysql:host=localhost;dbname=samlbackdrop', // Be sure to create this database!
    'store.sql.username' => 'YOUR-DB-USER',
    'store.sql.password' => 'YOUR-DB-PASSWORD',
```

## Setting up the authentication source for SimpleSAMLphp

For our Backdrop sites, we will be using the authentication source provided by `backdropauth`, called `backdrop-userpass`. This authentication source provides two "flavors": the "External", where the user is redirected to the IdP site Backdrop login screen, and then sent back to the SP Backdrop site, and the "UserPass", where the user is shown a default SimpleSAMLphp login screen and then is sent back to the SP site.

For the purposes of this tutorial, we will be using the "External" flavor, which makes the experience seamless, as the user will not see an extraneous login screen, but rather the familiar IdP Backdrop site login.
   
1. Edit the file `simplesamlphp/config/authsources.php` to add the following authentication source. This must be added within the `$config` array:

```php
$config = [

  'backdrop-userpass' => array('backdropauth:External',

    // The filesystem path of the backdrop directory.
    'backdroproot' => '/Users/XXX/Sites/localhost/idp/',  // This is the path to your Backdrop idp installation.

    // Whether to turn on debug
    'debug' => true,

    // the URL of the backdrop logout page
    'backdrop_logout_url' => 'https://idp.example.localhost:8890/user/logout',

    // the URL of the backdrop login page
    'backdrop_login_url' => 'https://idp.example.localhost:8890/user/login',

    'cookie_domain' => '.example.localhost',

    // The name of the cookie. This cookie is used to provide the uid to the 
    // SP site. Default: backdropauth5ssp. 
    // 'cookie_name' => 'backdropauth5ssp',

    // Which attributes should be retrieved from the backdrop site.
    'attributes' => array(
      array('backdropuservar'   => 'uid',  'callit' => 'uid'),
      array('backdropuservar' => 'name', 'callit' => 'cn'),
      array('backdropuservar' => 'mail', 'callit' => 'mail'),
      array('backdropuservar' => 'roles','callit' => 'roles'),
      ),
    ),

...
];
```

## Generating certificates for SimpleSAMLphp

SimpleSAMLphp needs certificates to work properly. Open your Mac's `Terminal` app, and head to the `simplesamlphp/cert` folder. Then, generate a certificate pair. In my configuration, this looks like:

```ssh
$ cd ~/sites/localhost/simplesamlphp/cert
$ openssl req -newkey rsa:3072 -new -x509 -days 3652 -nodes -out server.crt -keyout server.pem
```

## Creating symlinks to `~/sites/localhost/simplesamlphp/www`
Now we need to create symlinks inside our `idp` and `sp` folders, pointing at `~/sites/localhost/simplesamlphp/www`.

```ssh
$ cd ~/sites/localhost/idp
$ ln -s ~/sites/localhost/simplesamlphp/www simplesaml
$ cd ~/sites/localhost/sp
$ ln -s ~/sites/localhost/simplesamlphp/www simplesaml
```

This will allow the authentication source to access the SimpleSAMLphp library by going to the URL `https://idp.example.localhost:8890/simplesaml` or `https://sp.example.localhost:8890/simplesaml` when needed.


TO BE CONTINUED




 