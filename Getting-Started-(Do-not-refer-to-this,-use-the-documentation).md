# DO NOT USE THIS GOD DAMN GUIDE!
GO HERE: https://github.com/FSVAOS/VAOS/blob/master/Documentation/InstallationGuide.pdf

This guide will explain how to set up VAOS on your hosting environment.

# Prerequisites

* PHP version 5.6.4 or newer
* OpenSSL PHP Extension
* PDO PHP Extension
* Mbstring PHP Extension
* Tokenizer PHP Extension
* XML PHP Extension

# Installation

## Dedicated/Cloud/Shared Hosting With Shell (SSH) Access

Before you begin, you must ensure you have the following installed.

* Git
* Composer

Clone the VAOS repository on to your server using Git.

`$ git clone https://github.com/FSVAOS/VAOS.git`

Change your working directory to the `VAOS` folder.

`$ cd VAOS`

Install all dependencies required by VAOS using Composer.

`$ composer install`

Duplicate the `.env.example` file and name it `.env`.

`$ cp .env.example .env`

Open the `.env` file and add all the relevant configuration information such as your database credentials.

Generate a unique application key used for encrypted data like sessions.

`$ php artisan key:generate`

Ensure the document root of your web server is the `VAOS/public` folder. This could be accomplished using a symbolic link.

Go to `/setup` which will present you with a setup page where you will be prompted to enter the user information for your first user account. This account will automatically be made an administrator and you will be redirected to the Admin Panel once you have completed setup. This will also create all tables in the database necessary for VAOS.
***
