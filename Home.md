# Welcome to the LogCentral wiki!
>This is a work in progress, will be filling this documentation as write the code to version 1.0 :)

## What is LogCentral?
**LogCentral** is an app to keep all your logs organized in one place. LogCentral was developed so you don't have to look at those ugly log files anymore, so with it's fresh UI you can see the bigger picture fast and find a particular transaction easily.

## Install process
The installation process in very simple you just git clone this repo into your desire folder, then you should do these 4 steps:

- composer install
- configure your .env variables
- ``php artisan migrate`` (this will create all necessary tables)
- ``php artisan db:seed`` (this will seed your database with a default admin user. email = test@test.com password = admin)

After this your application should be ready to use. This have been tested on a 512 Mb ram droplet in DigitalOcean with no issue at all.


#### Configure .env variables

If you like to use the Google nocaptcha functionality and another settings you need to configure the .env file you should copy de .env.example to a file named .env and start from there. For example for the google captcha you need to update this variables:

NOCAPTCHA_SECRET=secret
NOCAPTCHA_SITEKEY=sitekey

## Troubleshooting

#### I can only see a white screen

This is often related with folder permission to the storage folder, a quick solution is to change it's permissions to 777

## Screenshots
<a href="https://raw.githubusercontent.com/dustycodecorp/dustycode-page/gh-pages/screenshots/logcentral/dashboard.png">
<img src="https://raw.githubusercontent.com/dustycodecorp/dustycode-page/gh-pages/screenshots/logcentral/dashboard.png" width="800">
</a>
