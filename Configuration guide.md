When configuring the IDM there are two different kinds of settings you will find. Firstly, there are the basic Horizon settings, the ones inherited from the original OpenStack Dashboard. Secondly, we have the new ones defined for our implementation.

## Horizon settings
Horizon is a complex project and comes with lots of settings and several settings files. Some of them require configuration for the IDM to work, others are fine with the default values and a lot others are unused. In this section we are going to cover the ones we need to set, for further reference please take a look at the official documentation at http://docs.openstack.org/developer/horizon/topics/settings.html  
### Local_settings
At **openstack_dashboard/local/local_settings.py**
* `OPENSTACK_API_VERSIONS` Commented out by default we need to activate it to use the Identity API v3 in our Keystone. Only matters to us the identity value. For example:  
`OPENSTACK_API_VERSIONS = {`  
   `"data_processing": 1.1,`  
   `"identity": 3,`  
   `"volume": 2`  
`}`
* `OPENSTACK_HOST = "Keystone server IP address"`
* `OPENSTACK_KEYSTONE_URL = "http://%s:5000/v3" % OPENSTACK_HOST`
* Configure these for your outgoing email host
 * `EMAIL_HOST = 'smtp.my-company.com'`
 * `EMAIL_PORT = 25`
 * `EMAIL_HOST_USER = 'djangomail'`
 * `EMAIL_HOST_PASSWORD = 'top-secret!'`

## IDM-speficic settings
### Local_settings
At **openstack_dashboard/local/local_settings.py**
* Keystone Account for the IDM to perform tasks like user registration
`OPENSTACK_KEYSTONE_ADMIN_CREDENTIALS = {`  
    `'USERNAME': 'the_username',`  
    `'PASSWORD': 'the_password',`  
    `'PROJECT': 'the_projectname',`  
    `'DOMAIN': 'the_domainname',`  
`}`  

* User registration settings **DEPRECATED: moving this part to the keystone backend**
 * `RESET_PASSWORD_DAYS = 1`  
 * `ACCOUNT_ACTIVATION_DAYS = 1`  
 * `EMAIL_LIST_TYPE` allows for email domain filtering on user registration. Set to 'whitelist', 'blacklist' or comment it out for no filtering  

* reCAPTCHA
 * `RECAPTCHA_PUBLIC_KEY = '6LcgXvwSAAHJKES48096Gr2KKc6cjWlVWtIcDAfa'`  
 * `RECAPTCHA_PRIVATE_KEY = '6LcgXvwSAAHJKFmlOhj1bsGzT8P6vmPpVq5KYjkA'`
 * `RECAPTCHA_USE_SSL = False`  
Get your keys at: https://www.google.com/recaptcha/admin#createsite  
More documentation at: https://github.com/praekelt/django-recaptcha  


### Django settings.py  
At openstack_dashboard/settings.py
* Añadir 'fiware_auth' a las apps de Django. **DEPRECATED: Hasta que se mueva el registro de usuarios del Django al Keystone**  
`INSTALLED_APPS = [`
    ...
    `'fiware_auth',`
`]`
