# Getting ready
* Install [VirtualBox](https://www.virtualbox.org/)
* Install [Vagrant](https://www.vagrantup.com/)
* Follow steps of the [Laravel homestead setup](https://laravel.com/docs/5.2/homestead#installation-and-setup)

# Set up
### Files 
* login into Vagrant and go to project directory (for me it was /data/www/lend.app)
* pull [develop branch](https://github.com/martins-giberts/lend.app/tree/develop)

### Backend setup
* In root directory, copy .env.example to .env
* Configure .env file DB settings:
`DB_DATABASE=loans`
`DB_USERNAME=homestead`
`DB_PASSWORD=secret`
* mysql database create empty schema - "loans"
* Log into Vagrant and go to project directory (for me it was /data/www/lend.app)
* apply db migration `>$ artisan migrate:refresh --seed`

### Frontend setup
* login into Vagrant and go to project directory (for me it was /data/www/lend.app)
* node should be already on the box,
* npm install
* bower install

After shiese steps, app should be up and running
 