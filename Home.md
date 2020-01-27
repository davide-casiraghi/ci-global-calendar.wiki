Welcome to the ci-global-calendar wiki!  

Below you can find informations about download the source code on your computer and join the **developer team**.

# How to Contribute to the CI Global Calendar project

0) The CI Global Calendar requires PHP 7

1) If you are not yet confident with Github you can follow this [great Github tutorial](https://guides.github.com/activities/hello-world/).  You can find some more info about contributing to a GitHub project in [this question](https://stackoverflow.com/questions/4384776/how-do-i-contribute-to-others-code-in-github) on StackOverflow or in [this tutorial.](https://www.pontikis.net/blog/how-to-collaborate-on-github-open-source-projects)

2) Fork the project

3) Setup your local environment: 
    - ```npm install```
    - ```composer install```
    - ```copy .env.example .env```
    - ```php artisan key:generate```
    - create on your local machine a database called **CIGC-local**
    - go to your .env file and set yours DB_USERNAME and DB_PASSWORD 
    - import the database file in your mysql database (ask to Davide the most updated vesion)
    - create an apache virtual host with the same url you set in the APP_URL parameter in .env
    - ```php artisan cache:clear```

4) Do your edits and commit a pull request

If you are using **Docker** for web development, to start just run: ```docker-compose up```

## Event package
The most of the functionalities related to events are provided by the Laravel Event Calendar package. Collecting them in a composer package allow a better maintainability.  
If you want to fix or improve this functionalities you are welcome to contribute to this package.  
https://github.com/davide-casiraghi/laravel-events-calendar

### Update the event package
To update the event package on the ci-global-calendar project:
1) ```composer update```
2) ```php artisan vendor:publish --force``` (you need this in case the views has been updated)
3) delete the migrations that has been created from the previous command. Leave just the one called **2018_12_17_103732_create_all_database_tables.php**
4) in the **resources/views/vendor/laravel-events-calendar** folder substitute all the occurrences of this string **@extends('laravel-events-calendar::layout')** with this one **@extends('layouts.app')**

## Developing tips
- If you are adding or modifying CSS or JS files, run **npm run watch**. Every time you save, it will compress with Laravel Mix the css and js listed in **webpack.mix.js**.
- If for security reasons you need to update an npm package:   
    - update the specific package or dependency version in **package-lock.json**
    - run ```npm install```
    - run ```npm run dev```
    - run the tests
- **Laravel cache** can be the source of many problems. To clean it run in console:   
```php artisan config:clear```

## Tests
In order to keep the code maintainable and improvable on the long term by a pool of developers, most of the functionalities of the calendar are tested by a series of unit test and browser test.

Unit tests and browser tests are implemented using **PHPUnit** and **Laravel Dusk**.  
Before creating the pull request please check the tests running in the project root folder:
- ```./vendor/bin/phpunit```
- ```php artisan dusk```

### Testing locally

**How to setup the local test environment**
Before running the tests you need to create another database that is used to create dummy datas by the test functions.
- create on your local machine a database called **CIGC-local-test**
- ```php artisan migrate --database=testing```
- create a file .env.testing in the root folder copying .env  (used by phpunit)
  - DB_CONNECTION=testing  
  - DB_DATABASE=CIGC-local-test
- create a copy of .env.testing and name it .env.dusk.local  (used by laravel dusk)
- in **composer.json** remove temporary "laravel/dusk" from "dont-discover", run **composer update** and add "laravel/dusk" again in "dont-discover", this because laravel/dusk should not be installed on the production and testing environments.

### Testing environment 

It's also available for the developers a testing environment, parallel to the production environment where is possible to test fixes and releases before roll them out on the production environment.  
This environment show the content of the branch **testing** that is almost aligned to the branch master and is reachable at this URL: [http://www.testing.ciglobalcalendar.net](http://www.testing.ciglobalcalendar.net)

### Production environment

The production environment show the content of the branch **master** and is reachable at this URL: [https://www.ciglobalcalendar.net](https://www.ciglobalcalendar.net)

Before deploying the branch master, compress with Laravel Mix the css and js listed in **webpack.mix.js** running:   
```npm run production```
  