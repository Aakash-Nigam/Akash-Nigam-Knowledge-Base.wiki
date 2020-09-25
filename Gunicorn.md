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

**syntax** : django-admin startproject folder_name

<p align="center">
  <img src="https://github.com/Aakash-Nigam/Akash-Nigam-Knowledge-Base/blob/master/Gunicorn/gunicorn_demo.PNG">
</p>

3. After create project in Django we will see some file present in the folder (Gunicorn_demo)

<p align="center">
  <img src="https://github.com/Aakash-Nigam/Akash-Nigam-Knowledge-Base/blob/master/Gunicorn/demo_file.PNG">
</p>
 
4. setting the Gunicorn server

Django’s primary deployment platform is WSGI. WSGI stands for Web Server Gateway Interface and it is the standard for serving Python applications on the web.

When you generate a new project using the start project command, Django creates a wsgi.py file inside your project directory. This file contains a WSGI application callable, which is an access point to your application. WSGI is used for both running your project with the Django development server, and deploying your application with the server of your choice in a production environment.

<p align="center">
  <img src="https://github.com/Aakash-Nigam/Akash-Nigam-Knowledge-Base/blob/master/Gunicorn/demo_file.PNG">
</p>

know we can test if Gunicorn is able to serve the project or not
`gunicorn --bind 0.0.0.0:8000 project_name.wsgi`

This was just how Gunicorn work's know Gunicorn and Nginx working

Now we will build a robust mechanism for Gunicorn so that it can communicate with the Django Application.

Gunicorn uses its .sock files to talks to other parts of the process. Sock files are Unix domain sockets that processes use to communicate. I personally prefer keeping the sock file in /var/log/gunicorn so it can be easily accessible by Nginx. Therefore we need to make a directory there.

`mkdir /var/log/gunicorn`

With that now create and open a systemd service file for Gunicorn with sudo privileges and add the below configuration.

`sudo nano /etc/systemd/system/gunicorn.service`

```
[Unit]
Description=gunicorn daemon
After=network.target

[Service]
User=unix_user_name
Group=www-data
WorkingDirectory=/path/to/the/project/directory
ExecStart=/path/to/virtual-env/bin/gunicorn --access-logfile - --workers 3 --bind unix:/var/log/gunicorn/project_name.sock project_name.wsgi:application

[Install]
WantedBy=multi-user.target
```
*Variables:*

* unix_user_name– By default it’s root
* project_name – Name of the project
* Number of workers – 3 in this example

The [Unit] section is for specifying meta description of the service and tell the init system to only start this service after the networking target has been reached.

In the [Service] section we have specified the User and group where the Gunicorn process will run, here we have to provide the working directory and full path of Gunicorn executable from the virtual environment.

Finally, the [Install] section informs the system to start the service when the regular multi-user system is up.

Now save the file and run the following commands to enable it on boot.

`sudo systemctl start gunicorn`
`sudo systemctl enable gunicorn`

*Verify Gunicorn Setup*
Setting up Gunicorn service can be error-prone hence it’s really important to verify it before moving forward.

`sudo systemctl status gunicorn`

If you get an output like following that means everything went right and Gunicorn service is up and running.

```
gunicorn.service - gunicorn daemon
   Loaded: loaded (/etc/systemd/system/gunicorn.service; enabled; vendor preset: enabled)
   Active: active (running) since Sat 2020-04-25 13:31:07 UTC; 2h 5min ago
 Main PID: 19668 (gunicorn)
```
If the output indicates an error has occurred you must have misconfigured something so check the logs to find it out. To see the Gunicorn logs run the following command.

`sudo journalctl -u gunicorn`

In case you had to make changes in the service file reload the daemon to reread the new service definition and restart the Gunicorn process by these commands.

```
sudo systemctl daemon-reload
sudo systemctl restart gunicorn
```

***

## References
* Official Gunicorn : https://gunicorn.org/
* Gunicorn doc : https://docs.gunicorn.org/en/stable/

***

<p align="right">
  <img width="300" height="100"src="https://github.com/Aakash-Nigam/Akash-Nigam-Knowledge-Base/blob/master/aakash%20nigam%20sign.jpeg">
</p> 