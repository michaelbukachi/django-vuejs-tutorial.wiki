## Introduction
This tutorial answers the question, _"How do I integrate Vue.js with Django?"_ Since you are reading this tutorial, I hope you know that **Django** is a Python web framework built for rapid web development. If not, and you probably think that we are talking about the movie :), then I would suggest reading about it [here](https://www.djangoproject.com/) before proceeding with this tutorial.

**Vue.js** is progressive framework for building user interfaces. If you are not familiar with it, you can read about it [here](https://vuejs.org/v2/guide/).

Now that you are familiar with both Django and Vue.js, we can begin. This tutorial builds upon the REST application from [here](http://www.django-rest-framework.org/tutorial/1-serialization/). If you haven't setup Django application as per the guide, I would suggest that you do that before proceeding.

## Setup
Before we proceed we need to install a couple of dependencies. We'll begin with the one required by Django, so run this command in your terminal:
```
pip install django-webpack-loader
```
Now we'll initialize our JavaScript dependencies. Run this in the root of your Django project:
```
npm init
```
Follow the prompts, entering the appropriate values. This will create a 'package.json' file which will hold all our JavaScript dependencies.

To add the dependencies, run:
```
npm install --save-dev axios bootstrap-sass gulp jquery node-sass sass-loader vue webpack babel-core babel-plugin-transform-runtime babel-preset-es2015 babel-preset-stage-0 babel-runtime css-loader style-loader vue-loader vue-html-loader vue-hot-reload-api
```
This will create a `node_modules` folder in the root of Django project. You can also check the `package.json` and you should see something close to this:
```
{
  "name": "my_django_vue",
  "version": "1.0.0",
  "description": "An app to integrate Django and Vue.js",
  "private": true,
  "scripts": {
    "prod": "gulp --production",
    "dev": "gulp watch",
    "test": "echo \"Error: no test specified\" && exit 1"
  },
  "keywords": [
    "python",
    "javascript",
    "webpack",
    "django"
  ],
  "author": "michael bukachi",
  "license": "ISC",
  "devDependencies": {
    "axios": "^0.16.2",
    "bootstrap-sass": "^3.3.7",
    "gulp": "^3.9.1",
    "jquery": "^3.1.0",
    "lodash": "^4.16.2",
    "node-sass": "^4.5.3",
    "sass-loader": "^6.0.5",
    "vue": "^2.0.1",
    "webpack": "^2.6.1",
    "babel-core": "^6.1.2",
    "babel-loader": "^6.1.0",
    "babel-plugin-transform-runtime": "^6.1.2",
    "babel-preset-es2015": "^6.1.2",
    "babel-preset-stage-0": "^6.1.2",
    "babel-runtime": "^5.8.0",
    "css-loader": "^0.23.0",
    "style-loader": "^0.13.0",
    "vue-loader": "^7.3.0",
    "vue-html-loader": "^1.0.0",
    "vue-hot-reload-api": "^1.2.0"
  }
}

```
Then reactivate when you’re ready to work again.

To install Django (in the virtual environment) run the following:
```
$ pip install django
```
You can check the version by running the following commands:
```
$ python
>>> import django
>>> django.get_version()
'1.11'
>>>
```
Also install **djangorestframework** with:
```
$ pip install djangorestframework
```
## Project setup
#### Setup Django project
```
$ django-admin startproject my_django_vue
```

This creates a new directory called “my_django_vue” with the basic Django directory and structures:
```
├── manage.py
    └── my_django_vue
        ├── __init__.py
        ├── settings.py
        ├── urls.py
        └── wsgi.py

```
Navigate into the "my_django_vue" directory and run:
```
$ python manage.py migrate
```
This will create the necessary tables in your database. By default, Django uses sqlite3 as its database. This can be easily be changed in the `settings.py` file, however, that is outside the scope of this tutorial.

After running the migrate command, this should be your new directory structure:
```
├── db.sqlite3
├── manage.py
└── my_django_vue
    ├── __init__.py
    ├── settings.py
    ├── urls.py
    └── wsgi.py
```
Now, launch the development server with:
```
$ python manage.py runserver
```
You should see the following output if Django and the database are setup correctly:
```
Performing system checks...

System check identified no issues (0 silenced).
June 13, 2017 - 22:03:03
Django version 1.11.2, using settings 'my_django_vue.settings'
Starting development server at http://127.0.0.1:8000/
Quit the server with CONTROL-C.
```
Point your browser at http://127.0.0.1:8000 and you should see the Django “It worked!” page.
Back in your terminal, kill the server by pressing CONTROL-C.

## Set up your Django app
Now let's create our app with:
```
$ python manage.py startapp myapp
```
Your project structure should now look like this:
```
├── db.sqlite3
├── manage.py
├── myapp
│   ├── admin.py
│   ├── apps.py
│   ├── __init__.py
│   ├── migrations
│   │   └── __init__.py
│   ├── models.py
│   ├── tests.py
│   └── views.py
└── my_django_vue
    ├── __init__.py
    ├── settings.py
    ├── urls.py
    └── wsgi.py

```
Now that we've created our app, let's proceed to create our models. Open up `models.py` in the myapp directory with your favourite text editor.