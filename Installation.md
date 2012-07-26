## Fedora

```
$ yum install --nogpgcheck http://nodejs.tchol.org/repocfg/fedora/nodejs-stable-release.noarch.rpm
$ yum install nodejs-compat-symlinks npm python-{pip,virtualenv} rubygem-{compass,sass}
[ Make sure to install at least version 0.12.2 of rubygem-compass. If not available as an RPM, you can use "gem install compass" ]
$ npm install -g coffee-script handlebars uglify-js
```

Follow the instructions on this page to build and install the elasticsearch server, but don't start it just yet: https://github.com/tavisto/elasticsearch-rpms

Before you start the elasticsearch daemon:

1. Edit the /etc/init.d/elasticsearch script and insert the following line at the beginning of the script (before it sources /etc/rc.d/init.d/functions):
```
SYSTEMCTL_SKIP_REDIRECT=1
```
2. In /usr/share/elasticsearch/bin/elasticsearch.in.sh, comment out the javaopts that reduces the per-thread stack:
```
#JAVA_OPTS="$JAVA_OPTS -Xss128k"
```

Then cd to the hypothesis/h subdirectory and run the following commands:
```
virtualenv --no-site-packages .
source bin/activate
pip install -r requirements.txt
```

To launch the service, you can use:
```
python run.py
```