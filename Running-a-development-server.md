### DEPRECATED - Important: This wiki documentation is deprecated. Please use the documentation included in the [main README of this project](https://github.com/ging/fiware-idm/blob/master/README.md)

If you want to run a simple server to try out and check the IdM installation or for developping purposes you can use Django's development server that comes with the IdM installation:  
`> sudo tools/with_venv.sh python manage.py runserver`  
or explicitly:
`> sudo tools/with_venv.sh python manage.py runserver 138.4.4.131:8000`  
For more documentation about this server head to (https://docs.djangoproject.com/en/1.7/ref/django-admin/#django-admin-runserver)  
**IMPORTANT NOTE:** From the Django-runserver documentation: _DO NOT USE THIS SERVER IN A PRODUCTION SETTING. It has not gone through security audits or performance tests_  

