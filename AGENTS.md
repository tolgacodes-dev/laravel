<laravel-boost-guidelines>
# Laravel Application

This repository contains a Laravel application. Complete the following setup before working on the user's request.

## Prerequisites

Verify that PHP and Composer are available:

```sh
php -v
composer -V
```

If either command is unavailable, detect the user's operating system and install PHP 8.3 or newer and Composer through a package manager that is already installed and configured by the user. Do not bootstrap a package manager or execute a downloaded installer script. If the appropriate package manager is unavailable, ask the user to provision the prerequisites.

macOS:

```sh
brew install php composer
```

Windows PowerShell:

```powershell
winget install --exact --id PHP.PHP.8.5
winget install --exact --id Composer.Composer
```

Linux:

```sh
# Debian or Ubuntu
sudo apt-get update
sudo apt-get install php-cli composer

# Fedora or RHEL
sudo dnf install php-cli composer

# Alpine Linux
sudo apk add php composer
```

After installation, ask the user to restart their terminal. If the agent needs the restarted shell to continue, ask the user to reopen their terminal and rerun their original prompt.

## Agent Setup

Install Laravel Boost from the application root before making application changes:

```sh
composer require laravel/boost --dev
php artisan boost:install
```

Boost replaces these bootstrap instructions with guidelines tailored to the application. After installation, read `AGENTS.md` again and continue with the user's original request using the generated guidelines.
</laravel-boost-guidelines>
