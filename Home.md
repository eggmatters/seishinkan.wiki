
# Seishinkan Development Guide:
Main site can be found at [http://www.karateonmanin.com](http://www.karateonmanin.com)

## Installation
Clone this repository:

On your local machine, go to where you want to put the repo (in the terminal). You do not need to create a folder for all of the files in the repo. By default, git will create a folder "seishinkan" you can change the name of the folder it will create with the clone command, see below:

### Shell codeblock conventions 
* `$` indicates your prompt. Also, this means you are logged in as yourself. 
* `#` indicates super user prompt.
* `<content>` indicates a value you supply
* `\\` at the end of a command means the command is continued on the next line (if copy pasting, you don't have to omit this. It is a valid bash operator)
* `#` is a shell comment, and are provided as descriptors. If copy pasted, shell will ignore them.
* `mysql >` MySQL prompt

Examples:
```bash
$ cd <your home directory> seishinkan
You would run: $ cd /home/eggmatters/seishinkan (your home directory.)
```
```
# service apachectl restart
You would run:
$ sudo apachectl restart
(most sudo commands will be provided as is though.)

$ wget https://mylongdoman.longdomains.com/super-long-path-to-resource?path= \
continued-on-next-line
```

### Preliminaries

#### Make sure PHP is version 7.0 or greater (PMF will not work on prior versions)
```bash
$ php -v
PHP 7.1.11-0ubuntu0.17.10.1 (cli) (built: Nov  1 2017 16:30:52) ( NTS )
``` 
If PHP _not_ 7*, then you will need to upgrade to latest and greatest PHP

#### Mysql will need to be compatible with PHP7. With an upgrade to 17.10, this should be well and good. 


### Clone repository:
Create a space in your home directory where you will work on the project. 
```
$ cd <home directory> # or anywhere you want to put the app
$ git clone https://github.com/eggmatters/seishinkan.git
```
### 

### Install PMF
So, I made the PMF as a separate component that you would install using Composer. Composer is the de-facto PHP package library. Just like you would install Ubuntu software using `apt-get` you use Composer to install 3rd party libs like the PMF.

Since the PMF isn't done yet, I haven't included it as an "official" composer repository. Luckily, you can install composer libraries from github. 

## Step One: Install Composer itself:
Checkout the instructions at [https://getcomposer.org/download/](https://getcomposer.org/download/). 
Follow the _first_ block: where it has:
```
php -r "copy('https://getcomposer.org/installer', 'composer-setup.php');"
php -r "if (hash_file('SHA384', 'composer-setup.php') === '544e09ee996cdf60ece3804abc52599c22b1f40f4323403c44d44fdfdd586475ca9813a858088ffbc1f233e9b180f061') { echo 'Installer verified'; } else { echo 'Installer corrupt'; unlink('composer-setup.php'); } echo PHP_EOL;"
php composer-setup.php
php -r "unlink('composer-setup.php');"
```
(you can run the above but the SHA384 bit may have changed.)
That will go to composer.org and download an installer script from where you're at. You will now have a file:
`composer-setup.php` 

Since Composer is pretty useful, widespread and stable, I like to install it as a system command. To do that, we'll make some slight tweaks to the install process:
```bash
$ sudo  php composer-setup.php --install-dir=/usr/local/bin
$ php -r "unlink('composer-setup.php');"
$ sudo mv /usr/local/bin/composer.phar /usr/local/bin/composer
``` 

That's it. We run the `composer-setup.php` script with the option to isntall it in `/usr/local/bin`. This is a dedicated directory for 3rd party software like this. Also, that directory is on your `$PATH` which means any executable file there can be run by just typing its name.

Speaking of which, comoser install unpacks a file: `composer.phar` which is a binary PHP file. It is customary to change its name to just "composer" so we do that in the last step with the `mv` command.

You are now ready to install the PMF.

### Overview
Composer gets directions for what to install from a file in your project called `composer.json` It is basically a manifest describing:
* software package to install
* Where to install it from
* which version(s) to install

I've already put a composer.json file in seishinkan (I had to to make it work), but here are the important bits:
```json
{
    "require": {
        "eggmatters/pmf": "dev-composer_setup"
    },
    "repositories": [
        {
            "type": "vcs",
            "url":  "git@github.com:eggmatters/pmf.git"
        }
    ]
}
```
the "require" directive says that PMF needs composer to run. "dev-composer_setup" is a special value that lets me run it from git as opposed to the official composer site.

The "repositories" tells composer where ti is located and how to find it. (Note: "vcs" just means "version constrol system" or "git")

From the seishinkan directory, run the install:
```
$ composer install
```
That's it! 

For _any_ composer library, it installs packages in an additional folder on your project called `vendor`. We just have the one. We may install more later. Also, if the PMF installs other packages of it's own, it would include them here as dependencies.

### Install database
Even though seishinkan is presently a static site, it won't stay that way. When you install the PMF, it is going to automatically try to find a DB connection and probably throw a fit when it doesn't find one. Luckily, we can tell it specifics about what to connecto to and how to do it. To do that, let's just set up a default MySQL database for it. 

Log into MySQL, either via command line, or GUI client (MySQL workbench) and create a scema and user:
```mysql
CREATE DATABASE `<whatever>`; // could be seishinkan, karate or anything. this is only so PMF will work.
CREATE USER '<db username>'@'localhost' \
IDENTIFIED BY PASSWORD '<db user password>';
GRANT ALL ON = <whatever>.* TO '<db username>'@'localhost';
```
REMEMEMBER `<whatever>`,`<db username>` and `<db user password>` are values _you supply_.

You're all set here. Seishinkan is just a copy of the PMF app and it still has a bunch of cruft from development and testing. Namely, old controller routes (which just spit out json of db results) are still there. If you want, you can load my testing script from there:
https://github.com/eggmatters/pmf/blob/master/postsschema.sql
Change `pmf_db` to whatever you named yours.

### Tell PMF where the db is.
In a code editor, open up this file in the seishinkan directory:
`/seishinkan/configurations/schemaConnectorTrait.php`

Add the DB, DB User and DB Password you used in the MySQL Commands above:
```php
trait schemaConnectorTrait {
  protected static function getConnectorConfiguration() {
    return array(
      'Connector' => \core\connectors\DBConnector::class,
      'ConnectorConfig' => array(
        'host'   => 'localhost',
        'dbName' => '<whatever>',
        'user'   => '<db user>',
        'pass'   => '<db password>'
      ),
      'ConnectorCache' => \utilities\cache\DBCache::class,
      'Normalizer' => \utilities\normalizers\DBNormalizer::class
    );
  }
}
```
(a @todo for the PMF is to encrypt those)
IMPORTANT!! Before you push up changes. Make absolutely sure that this file is not included. Even though the db connection is local to your machine, you do not want to spread passwords & such on github. Plenty of trolls out there collecting that type of data.

At the toplevel of `seishinkan` there is a "hidden" file: `.gitignore`. Open it and add:

```
configurations/schemaConnectorTrait.php
```
at the end (if it's not already there.)

The PMF is ready to go! The last installation step is to add it to Apache:

### Set up Apache Virtual host
(Make sure you have apache2 installed: `which apache2`)
Open up `/etc/hosts/` and add the following:

```
127.0.1.1       development.karateonmain.com
```
Make sure the IP isn't specified elsewhere in the hosts file. If so, you can change the last two numbers (`1.1`) to something unique.

Copy and add the following to `/etc/apache2/sites-available/seishinkan.conf`
```
<VirtualHost 127.0.1.1:80>
	ServerName sheishinkan

	ServerAdmin webmaster@localhost

	<Directory /home/<path to>/seishinkan>
    	  Options Indexes FollowSymLinks
    	  AllowOverride All
    	  Require all granted
	</Directory>

	DocumentRoot /home/<path to>/seishinkan/html

	# Available loglevels: trace8, ..., trace1, debug, info, notice, warn,
	# error, crit, alert, emerg.
	# It is also possible to configure the loglevel for particular
	# modules, e.g.
	#LogLevel info ssl:warn

	ErrorLog ${APACHE_LOG_DIR}/error.log
	CustomLog ${APACHE_LOG_DIR}/access.log combined
</VirtualHost>
```
Next, ensure that you have `mod rewrite` enabled:
```
$ sudo a2enmod rewrite
```
Then add the site to Apache:
```
$ sudo a2ensite seishinkan.conf
## Restart apache:
$ sudo apach2ctl restart
```
You should now be able to navigate to:

http://development.karateonmain.com

in your browser.

Congratulations!





