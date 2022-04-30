## Clone The Project
1. CD into the working directory.
1. Open a terminal and run the following commands:
1. git clone https://github.com/ibtehaz/star-wars-blog.git
1. cd star-wars-blog

## Install Laravel Dependencies
1. composer install
## Install Frontend Dependencies
1. npm install && npm run dev
## Configuration
1. Ask repository owners for .env and database credentials
## Migrate Database
1. PHP artisan migrate
## Run Application
1. PHP artisan serve

# To SAIL-ize your application
To Sail-ize our web application, run the following command after cloning the repository:
composer require laravel/sail --dev && php artisan sail:install 
After the command ran, we should select 0 for MySQL to install MySQL as part of the docker-compose file created by Laravel Sail.
At this point, make sure we have the docker-compose.yml file created at the root of the project. If the file is created, we can run the following command to build and run the needed containers:
COMPOSE_DOCKER_CLI_BUILD=1 DOCKER_BUILDKIT=1 ./vendor/bin/sail build
As Laravel Sail is a wrapper on top of Docker compose, we can use a BuildKit to instruct docker-compose to build the needed containers. Docker BuildKit is build enhancement available in the newer versions of Docker that makes the docker build faster and efficient.
To run the containers we will run the following command:
./vendor/bin/sail up
Add the APP key in the .env running the following command after the container are running:
./vendor/bin/sail artisan key:generate
After that to create the database structure run the migrations with:
./vendor/bin/sail artisan migrate --force
Visit our wiki page to learn more about how to use our blog application.