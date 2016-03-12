# Developer Manual #

The purpose of this manual is to help developers start working  on the project. it is by no means complete nor comprehensive. concepts is set in 2 parts, Technologies used and project structure  I explained in details as follows. I would also provide user profile module details and multiple code examples to clear the concept

### Technologies And Tools Used ###
* [php](http://php.net) for the backend processing
* [Laravel](http://laravel.com)  Framework version 5.1
* [Semantic Ui](http://semantic-ui.com) for styling the ui elements
* [Composer](https://getcomposer.org) for managing php packages

### Main Structure Of The Project ###
the project folder consist of several folders as follows:
* **public:** this folder the web server root folder which users can access all files on it I include style sheets, javascript and images to this directory on separate folders.
* **resources:** the **V** of mvc is included on the view folder of this directory. there is a folder **layouts** that contains the layout of app for main page, profile etc. for each controller there is a specific folder that contain the views of that controller. on partials directory there are partial widgets that included in views.
* **database:** this folder contains the database migrations and seeders.
* **config:** config file of database, mail, caching etc, is included on this directory.
* **app** this directories is the house of main backend processing and includes some sub directories:
    * **Http:** it contains the controllers, middlewares, and route file. in laravel since version 5.1 the structure of the app folder has changed and now controllers and routes are placed in the **Http** folder. the main controller of the app is the ProfileController which contains the logic for fetching user profile information like educations, experiences, courses, skills etc. there is a specific controller for these parts also.
    * **Repositories:** for every model there is a repository folder on this directory and it's main purpose is to connect to database fetching or inserting data to it. repositories implement an interface class with more or less same name. in order to use repository on your controller you should bind it on RepositoryServiceProvider like this
    ```php
    $this->app->bind(
                'App\Repositories\User\UserRepositoryInterface',
                'App\Repositories\User\DbUserRepository'
            );
    ```
    * **Mailers:** this directory include Mailing facilities for sending emails.
    * **Providers:** providers are classes that has a register function that will execute on each request.

### User profile Module  ###
