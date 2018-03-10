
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
### to clone into "seishinkan" directory:
$ git clone https://github.com/eggmatters/seishinkan.git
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






