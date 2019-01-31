## Installation of Packages and Software for Mac-based development

### Required:
* [Homebrew](https://brew.sh/)
* [Composer 1.8.0](https://getcomposer.org/)
* [Laravel Framework](https://laravel.com/docs/4.2)
* [PHP Storm](https://www.jetbrains.com/phpstorm/) / [IntelliJ IDEA](https://www.jetbrains.com/idea/)
* [MAMP](https://www.mamp.info/en/) 

### Steps:
1. From the command line (through terminal, iTerm, or your shell of choice) install Homebrew pasting the following   command: `/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"`

2. Once Homebrew has been successfully installed, you can go ahead and install Composer using: 
   `brew install composer`

3. After Composer has finished installing, Laravel can be installed with:<br/>
   `composer global require "laravel/installer=~1.1"`

4. You'll also need to append `~/.composer/vendor/bin` to your PATH. This can be done with
   `PATH=$PATH:~/.composer/vendor/bin`. _This allows you to run the_ `laravel` _command in terminal._


**_Finish installation instructions for PHP Storm / IntelliJ and MAMP_**