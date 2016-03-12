# Developer Manual #

The purpose of this manual is to help developers start working  on the project. it is by no means complete nor comprehensive. concepts is set in four parts I explained in details as follows:

### Technologies And Tools Used ###
* [php](http://php.net) for the backend processing
* [Laravel](http://laravel.com)  Framework version 5.1
* [Semantic Ui](http://semantic-ui.com) for styling the ui elements
* [Composer](https://getcomposer.org) for managing php packages

### Main Structure Of The Project ###
the project folder consist of several folders as follws:
* **public:** this folder the web server root folder which users can access all files on it I include style sheets, javascript and images to this directory on separate folders.
* **resources:** the **V** of mvc is included on the view folder of this directory. there is a folder **layouts** that contains the layout of app for main page, profile etc. for each controller there is a specific folder that contain the views of that controller. on partials directory there are partial widgets that included in views.
* **database:** this folder contains the database migrations and seeders.
* **config:** config file of database, mail, caching etch is included on this directory.
* **app** this directories is the house of main backend processing and includes some sub directories:
    * **Controllers:** 