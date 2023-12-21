Co2 Calculator 
========

This is a Co2 calculator. It can calculate the personal carbon footprint and store the result in a database. 


Features
--------

- User login
- User management 
- calculate co2 footprint
- compare co2 footprint to older calculations


Installation
------------

Make sure you have python installed.
Install $project by running:


    ...\> py -m pip install Django



Database
---------

You need to set-up the database:

         'ENGINE': 'django.db.backends.mysql',
         'NAME': 'userlogin',
         'USER': 'root',
         'PASSWORD':'root',
         'HOST':'127.0.0.1',
         'PORT':'3306',


Run the server
---------------

To start the server after the initial set-up:

     Path from your folder \Co2-main\django>django\Scripts\activate

     after that: cd Your Folder Path\Co2-main\django\login\account

     then: Your Folder Path\Co2-main\django\login\account>python manage.py runserver

     copy http://127.0.0.1:8000/ to the browser

    