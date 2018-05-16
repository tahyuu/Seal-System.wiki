Welcome to the Seal-System wiki!
#### How to Install django.

```
yum -y install epel-release
yum -y install python-pip
pip install --upgrade pip
python -m pip install --upgrade pip setuptools
pip install django
```
#### How to create a project

```
django-admin startproject Seal
# need to update setting for templates
'DIRS': [os.path.join(BASE_DIR, 'helloworld/templates')],
```
#### How to start the server
```
#stop the firewall
systemctl status firewalld
systemctl stop firewalld
chkconfig firewalld off
#update the Setting.
ALLOWED_HOSTS = ['*',]
#start the runserver
python manage.py migrate
python manage.py runserver 0.0.0.0:8000
```
#### to check the project works fine
```
curl http://127.0.0.1:8000/
```
#### How to enable admin web page.
```
./manage.py createsuperuser
#in url.py enable below line
    url(r'^admin/', admin.site.urls),
```

#### How to install vue-cli.
```
yum install -y npm
yum install libtool automake autoconf gcc-c++ openssl-devel
最新稳定版本
npm install vue
最新稳定 CSP 兼容版本
npm install vue@csp
安装命令行工具
npm install -g vue-cli
创建一个基于 "webpack" 模板的新项目
vue init webpack vue-project
