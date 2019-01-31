## Installation of Packages and Software for Mac-based development

### Required:
* [Homebrew](https://brew.sh/)
* [Composer 1.8.0](https://getcomposer.org/)
* [Laravel Framework](https://laravel.com/docs/4.2)
* [PHP Storm](https://www.jetbrains.com/phpstorm/) / [IntelliJ IDEA](https://www.jetbrains.com/idea/)
* [MAMP](https://www.mamp.info/en/) - Optional

### Steps:
1. From the command line (through terminal, iTerm, or your shell of choice) install Homebrew pasting the following   command: `/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"`

2. Once Homebrew has been successfully installed, you can go ahead and install Composer using: 
   `brew install composer`

3. After Composer has finished installing, Laravel can be installed with:<br/>
   `composer global require "laravel/installer=~1.1"`

4. You'll also need to append `~/.composer/vendor/bin` to your PATH. This can be done with
   `PATH=$PATH:~/.composer/vendor/bin`. _This allows you to run the_ `laravel` _command in terminal._

5. If you don't already have PHP Storm, or IntelliJ IDEA, installed in your machine you can install them using the link(s) provided above. If you decide to use IntelliJ IDEA you'll want to download the _Ultimate_ version. Either way both will download a .dmg (Disk Image) file that will allow you to install either program easily by just following their instructions.

- you can run local development through PHPStorm and IntelliJ IDEA using the following [guide](https://www.jetbrains.com/help/phpstorm/laravel.html). 

6. (Optional) You can also download MAMP for help with local development. Download the .pkg file for Mac and follow the installation instructions. If you decide to use MAMP you'll have to create a copy of repository and move it to the application's ``htdocs`` folder doing the following: ``cp -r /path/to/Adopt-A-Meal/ /Applications/MAMP/htdocs/``