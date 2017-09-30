First of all I created virtual environment using python3. You had already installed `python3` and `pip3`.
I just created virtulanenv in `/home/jfraixedes#` called `el` by following command

`$ virtualenv -p python3 <desired-path>` 

This is actual command I ran.
`$ virtualenv -p python3 el`

You can activate this using `source el/bin/activate`  

![el](https://github.com/kishorpawar/workdone/blob/master/el-env.png)


Then I installed requirements in el virtualenv, including gunicron. Note that there are separate installables for python3.x. Also note that I uninstalled earlier gunicorn installation.

Then I did following changes in gunicorn configuration.  

![gunicorn_start](https://github.com/kishorpawar/workdone/blob/master/gunicorn_start.png)


Then I made the changes in django settings and wsgi as below.
 
![file changes](https://github.com/kishorpawar/workdone/blob/master/file%20changes..png)

That’s it.
After this has been done. Just restarted the application using.

`supervisorctl restart all`

Here is how I added `media` directive in `/etc/nginx/sites-available/elescape`

![media](https://github.com/kishorpawar/workdone/blob/master/image.png)

then restart nginx by the following command

`systemctl restart nginx.service`