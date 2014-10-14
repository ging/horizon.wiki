## Python
Usamos la librería Python de https://github.com/openstack/python-keystoneclient. La documentación no es muy buena. De todas maneras, horizon trae un wrapper alrededor de la librería que simplifica la gestion de la connexion (el client) y es la que usamos en general.  
Para funciones especificas de nuestro projecto que no soporta el wrapper de horizon tenemos el nuestro propio (por ejemplo para crear y activar usuarios o usar el api de OAuth2.0). Se encuentra en **openstack_dashboard/fiware_api/keystone.py**

## CLI
**No usar la que viene en python-keystoneclient!!!** Esa es antigua y esta deprecated. Nos puede valer para salir del paso pero no soporta muchas funcionalidades de la Identity APIv3 (por ejemplo el cambio de nombre de tenant a project)  
Usar: https://github.com/openstack/python-openstackclient  
Mas info:
https://wiki.openstack.org/wiki/OpenStackClient