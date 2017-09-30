First of all I created virtual environment using python3. You had already installed python3 and pip3.
I just created virtulanenv in /home/jfraixedes# called el by following command

$ virtualenv -p python3 <desired-path> 

This is actual command I ran.
$ virtualenv -p python3 el

You can activate this using source el/bin/activate  

![](https://drive.google.com/open?id=0BwnJad0eJnWtVDI4NF8xeV90WWc)


Then I installed requirements in el virtualenv, including gunicron. Note that there are separate installables for python3.x. Also note that I uninstalled earlier gunicorn installation.

Then I did following changes in gunicorn configuration.  

![gunicorn_start](https://drive.google.com/open?id=0BwnJad0eJnWta2Q0WjZDeUhhZ3c)


Then I made the changes in django settings and wsgi as below.
 
![file changes](https://drive.google.com/open?id=0BwnJad0eJnWtSkNURnZzRzFkOGs)

That’s it.
After this has been done. Just restarted the application using.

supervisorctl restart all.
