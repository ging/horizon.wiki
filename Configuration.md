Si hemos seguido los pasos de [[Instalación]] tenemos un archivo de settings en **openstack_dashboard/local/local_settings.py**. Este archivo esta en el gitignore así que toca hacerlo a manija.

## Genéricos de horizon
 Son los detalles de configuración específicos para cada instalación de horizon.
Nos interesan los siguientes settings:
* `OPENSTACK_API_VERSIONS` Viene comentado por defecto pero nos interesa activarlo para usar el Identity API v3 de Keystone. Solo nos interesa el valor de identity Por ejemplo: `OPENSTACK_API_VERSIONS = {`
   `"data_processing": 1.1,`
   `"identity": 3,`
   `"volume": 2`
`}`
* `EMAIL_BACKEND` **TODO**
* `OPENSTACK_HOST = "IpdelKeystoneServer"`
* `OPENSTACK_KEYSTONE_URL = "http://%s:5000/v3" % OPENSTACK_HOST`

## Específicos del IdM
Hay que añadir los siguientes settings en **openstack_dashboard/local/local_settings.py**

`OPENSTACK_KEYSTONE_ADMIN_CREDENTIALS = {`  
    `'USERNAME': 'the_username',`  
    `'PASSWORD': 'the_password',`  
    `'PROJECT': 'the_projectname',`  
    `'DOMAIN': 'the_domainname',`  
`}`  
`RESET_PASSWORD_DAYS = 1`  
`ACCOUNT_ACTIVATION_DAYS = 1`  

***
### obsoleto
Hasta que se mueva el registro de usuarios del Django al Keystone debemos añadir **'fiware_auth'** a las apps de Django. En **openstack_dashboard/settings.py**:  
`INSTALLED_APPS = [`
    ...
    `'fiware_auth',`
`]`
