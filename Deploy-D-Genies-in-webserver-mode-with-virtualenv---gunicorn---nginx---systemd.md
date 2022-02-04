For this recipe, we will use CentOS 7 as Linux distribution.

## Install D-Genies in a virtualenv

**Note**: All this section commands will be done as `root` user, or prefixed with `sudo`.

### Requirements

We will install D-Genies as `root` user, but D-Genies will be run by the user `dgenies`.
We create then the user `dgenies`:

```
# We add the user
useradd -m dgenies dgenies

# We can also set the user password
passwd dgenies
```

D-Genies is written for Python 3.5+. It can be installed with the following command:

```
yum install -y python3 python-3-devel python3-pip
```

D-Genies also needs the following system dependencies.

```
yum install -y  "@Development tools" time zlib-devel libjpeg-turbo-devel libsq3-devel
```

Finally, a good practice it use a virtual environment to install python packages that are not managed by the distribution repository.

```
yum install -y python-virtualenv
```

### Install D-Genies

First, we create the virtual environment for D-Genies:

```
virtualenv -p python3 /usr/local/venv/dgenies
```

Then, we activate it:

```
source /usr/local/venv/dgenies/bin/activate
# we check which python3 we use
which python3
# must return /usr/local/venv/dgenies/bin/ptyhon3
```

Finally, we install D-Genies.

```
cd /tmp
git clone https://github.com/genotoul-bioinfo/dgenies.git dgenies.git
cd gdenies.git
python3 setup.py install
```

You can also install D-Genies from `pip`, but `pip` behaviour as changed over time. Recent `pip` version do not copy some D-Genies files in the right place anymore. If you want to try, you can use the following command:

```
python3 -m pip install dgenies
```

### Configure D-Genies

From this step, you can configure D-Genies by editing the `/etc/dgenies/application.properties` file and run it directly with the ` dgenies run -m webserver` command, but it is not the way to serve wsgi application in production mode.

**TO DEVELOP**

## Use `gunicorn` to serve flask application

We use `gunicorn` in order to serve D-Genies as wsgi application. We install it this way, in the D-Genies virtualenv:

### Install gunicorn

```
source /usr/local/venv/dgenies/bin/activate
python3 -m pip install "gunicorn>=20.1"
```

D-Genies can be now launched this way:

```
/usr/local/venv/dgenies/bin/gunicorn -b 127.0.0.1:8000 'dgenies:launch(debug=True)'
```

where `-b 127.0.0.1:8000` only allows localhost to connect to D-Genies on the port 8000 (with http protocol). Please use your own ip if you connect from distant computer, or 0.0.0.0 to allow everybody.

### Configure gunicorn

There is many ways to [configure gunicorn](https://docs.gunicorn.org/en/stable/configure.html).

We choose to use a configuration file for gunicorn. We create `/etc/dgenies/gunicorn.conf.py` file with the following content:

```
import multiprocessing                                                                                                 

proc_name = "dgenies"
bind = "127.0.0.1:8000"
workers = multiprocessing.cpu_count() + 1
accesslog = "/home/dgenies/logs/gunicorn.access.log"
errorlog = "/home/dgenies/logs/gunicorn.error.log"
```

Now it is possible to run D-Genies this way.

```
/usr/local/venv/dgenies/bin/gunicorn --config=/etc/dgenies/gunicorn.conf.py 'dgenies:launch(debug=True)'
```

## Nginx proxy for gunicorn

[gunicorn documentation](https://docs.gunicorn.org/en/stable/deploy.html#nginx-configuration)

## D-Genies as a systemd service

[gunicorn documentation](https://docs.gunicorn.org/en/stable/deploy.html#systemd)

We create a systemd service file `/etc/systemd/system/dgenies.service` with following contents:

```
[Unit]
Description=D-Genies gunicorn daemon
# Requires=dgenies.socket
After=network.target remote-fs.target nss-lookup.target

[Service]
Type=notify
User=dgenies
Group=dgenies
# another option for an even more restricted service is
# DynamicUser=yes
# see http://0pointer.net/blog/dynamic-users-with-systemd.html
RuntimeDirectory=dgenies
ExecStart=/usr/local/venv/dgenies/bin/gunicorn --config=/etc/dgenies/gunicorn.conf.py 'dgenies:launch()'
ExecReload=/bin/kill -s HUP $MAINPID
#ExecStop = /bin/kill -s TERM $MAINPID
KillMode=mixed
TimeoutStopSec=5
PrivateTmp=true

[Install]
WantedBy=multi-user.target

```

We reload then the systemctl daemon in order to take in account our service:

```
systemctl daemon-reload
```

Now we can start D-Genies:

```
systemctl start dgenies
```

D-Genies can be stopped this way:

```
# We stop the flask application
systemctl stop dgenies

# We can also stop the local scheduler launched by the flask app.
sudo -u dgenies /usr/local/venv/dgenies/bin/dgenies clear -c
```
