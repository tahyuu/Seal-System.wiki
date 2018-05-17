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


$ python manage.py makemigrations TestModel  # 让 Django 知道我们在我们的模型有一些变更
$ python manage.py migrate TestModel   # 创建表结构
```
### How to start a new app
```
./manage.py startapp TestModel
$ python manage.py makemigrations TestModel  # 让 Django 知道我们在我们的模型有一些变更
$ python manage.py migrate TestModel   # 创建表结构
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

#### show in chinese
```
#-*- coding: UTF-8 -*-

LANGUAGE_CODE = 'zh-Hans'
```
#### 

### how to save image
```
pip install Pillow
```