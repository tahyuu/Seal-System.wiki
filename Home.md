Welcome to the Seal-System wiki!
# How to Install django.

```
yum -y install epel-release
yum -y install python-pip
pip install --upgrade pip
python -m pip install --upgrade pip setuptools
pip install django
```
# How to create a project

```
django-admin startproject Seal
'DIRS': [os.path.join(BASE_DIR, 'helloworld/templates')],
```
# How to start the server
```
python manage.py migrate
python manage.py runserver 0.0.0.0:8000
```
# to check the project works fine
```
curl http://127.0.0.1:8000/
```