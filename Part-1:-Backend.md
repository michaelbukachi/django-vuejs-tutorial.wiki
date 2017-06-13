## Introduction
This tutorial answers the question, _"How do I integrate Vue.js with Django?"_ Since you are reading this tutorial, I hope you know that **Django** is a Python web framework built for rapid web development. If not, and you probably think that we are talking about the movie :), then I would suggest reading about it [here](https://www.djangoproject.com/) before proceeding with this tutorial.

**Vue.js** is progressive framework for building user interfaces. If you are not familiar with it, you can read about it [here](https://vuejs.org/v2/guide/).

Now that you are familiar with both Django and Vue.js, we can begin. For this tutorial we will be building a responsive web application for managing inventory. Django will be used for the backend while Vue.js will be used as the frontend which will be making REST calls to the backend.

## Tutorial requirements
You should have some Python experience and know basic Unix bash commands (Sorry windows guys:)). However, this tutorial can easily adapted to a windows machine as long as you are familiar with the windows command line. We will be using `djanog` as well as `djangorestframework` which will aid with the REST  calls.

## virtualenv
It’s common practice to use a [virtualenv](http://www.virtualenv.org/en/latest/) (virtual environment) for your Python projects in order to create self-contained development environments (also called “sandboxes”). The goal of virtualenv is to prevent different versions of libraries/packages from messing with each other.
In order to install virtualenv simply run the follow command:

`$ pip install virtualenv`

You can verify that it is installed properly with:
```
$ virtualenv --version
15.0.3
```

## Django Install
First we setup our development environment:
```
$ mkdir django_vuejs
$ cd django_vuejs
$ virtualenv env
$ source env/bin/activate
```
You should see `(env)` before your prompt, `(env)$`, indicating that you’re running within the ‘env’ virtualenv.

To exit the virtualenv, type the following command:

```
$ deactivate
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