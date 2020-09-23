<img align="right" width="200" height="200" src="https://github.com/Aakash-Nigam/Akash-Nigam-Knowledge-Base/blob/master/curaksha%20img.jpeg">

# Gunicorn

<p align="center">
  <img width="600" height="200" src="https://github.com/Aakash-Nigam/Akash-Nigam-Knowledge-Base/blob/master/Gunicorn/gunicorn.PNG">
</p>                

***
## Index
1. [What is Gunicorn?](https://github.com/Aakash-Nigam/Akash-Nigam-Knowledge-Base/wiki/Gunicorn#what-is-gunicorn)
2. [Features](https://github.com/Aakash-Nigam/Akash-Nigam-Knowledge-Base/wiki/Gunicorn#features)
3. [Requirements](https://github.com/Aakash-Nigam/Akash-Nigam-Knowledge-Base/wiki/Gunicorn#requirements)
4. [How to deploy Gunicorn in Django?](https://github.com/Aakash-Nigam/Akash-Nigam-Knowledge-Base/wiki/Gunicorn#how-to-deploy-gunicorn-in-django)
> * [What is Django?](https://github.com/Aakash-Nigam/Akash-Nigam-Knowledge-Base/wiki/Gunicorn#what-is-django)
> * [How to install Django?](https://github.com/Aakash-Nigam/Akash-Nigam-Knowledge-Base/wiki/Gunicorn#how-to-install-django)
> * [Installation of gunicorn](https://github.com/Aakash-Nigam/Akash-Nigam-Knowledge-Base/wiki/Gunicorn#installation-of-gunicorn)
5. [Working of gunicorn with framework](https://github.com/Aakash-Nigam/Akash-Nigam-Knowledge-Base/wiki/Gunicorn#working-of-gunicorn-with-framework)
6. [Practical time](https://github.com/Aakash-Nigam/Akash-Nigam-Knowledge-Base/wiki/Gunicorn#practical-time)
7. [References](https://github.com/Aakash-Nigam/Akash-Nigam-Knowledge-Base/wiki/Gunicorn#references)

***

## What is Gunicorn?

**Gunicorn (Green Unicorn) is a WSGI (Web Server Gateway Interface) server implementation commonly used to run python web applications and implements [PEP 3333 server](https://www.python.org/dev/peps/pep-3333/) standard specifications, therefore, it can run web applications that implement application interface. Web applications written in Django, Flask, Bottle etc for implements application interface.**

***

## Features
 
* Natively supports WSGI, Django, and Paster
* Automatic worker process management
* Simple Python configuration
* Multiple worker configurations
* Various server hooks for extensibility
* Compatible with Python 3.x >= 3.5

***

## Requirements
1. Python 3.5 or higher
2. A python framework
3. And gunicorn

***

## How to deploy Gunicorn in Django?

### What is Django?
Django is a python web framework used for developing web applications. It is fast, secure and scalable.

### How to install Django?
**Syntax:** `pip install django`

<p align="center">
  <img src="https://github.com/Aakash-Nigam/Akash-Nigam-Knowledge-Base/blob/master/Gunicorn/django_pip.PNG">
</p> 

### Installation of gunicorn 
**Command:** `pip/pip3 install gunicorn`
 
<p align="center">
  <img src="https://github.com/Aakash-Nigam/Akash-Nigam-Knowledge-Base/blob/master/Gunicorn/gunicorn_pip.PNG">
</p> 

## Working of gunicorn with framework

<p align="center">
  <img src="https://github.com/Aakash-Nigam/Akash-Nigam-Knowledge-Base/blob/master/Gunicorn/g_work_flow.PNG">
</p> 
 
***

### Practical time
1. Create a project to show demo with Gunicorn I am using Django for this we can also use other framework of python
2. Create a Django project using 

`django-admin startproject Gunicorn_demo`

**syntax** : django-admin startproject foldername

<p align="center">
  <img src="https://github.com/Aakash-Nigam/Akash-Nigam-Knowledge-Base/blob/master/Gunicorn/gunicorn_demo.PNG">
</p>

3. After create project in Django we will see some file present in the folder (Gunicorn_demo)

<p align="center">
  <img src="https://github.com/Aakash-Nigam/Akash-Nigam-Knowledge-Base/blob/master/Gunicorn/demo_file.PNG">
</p>
 
***

## References
* Official Gunicorn : https://gunicorn.org/
* Gunicorn doc : https://docs.gunicorn.org/en/stable/

***

<p align="right">
  <img width="300" height="100"src="https://github.com/Aakash-Nigam/Akash-Nigam-Knowledge-Base/blob/master/aakash%20nigam%20sign.jpeg">
</p> 