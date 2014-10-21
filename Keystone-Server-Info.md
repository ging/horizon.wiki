This section covers some basics about the Keystone Server that affect the IDM and/or are useful for developing and testing.  
**For specific information about our custom extensions like the OAuth2.0 extension please check:** https://github.com/ging/keystone/wiki/Home

## Instalación
Para tener un entorno de desarrollo Keystone:
http://docs.openstack.org/developer/keystone/setup.html

Para instalar un Keystone sin más:
http://docs.openstack.org/developer/keystone/installing.html

## Configuración
Documentación general:
http://docs.openstack.org/developer/keystone/configuration.html

Configurar servicios:
http://docs.openstack.org/developer/keystone/configuringservices.html
Para que Keystone funcione bien no vale solo con instalarlo, tenemos que indicarle que servicios estan activados y donde corren, que consiste en añadirlos al catálogo (de momento solo nos interesa el **Keystone Identity Service**).

## Información extra
Por si se ha optado por instalar keystone a mano y no por apt aqui vienen agunas cosas interesantes
http://docs.openstack.org/developer/keystone/developing.html
Una util es un script que trae para inicializar la bd con algunos usuarios y servicios, en tools/sample_data.sh y no tener que configurar todo esto a manija.

### OJO! 
El ejemplo de uso que viene en la web (`$ OS_SERVICE_TOKEN=ADMIN tools/with_venv.sh tools/sample_data.sh`) te configura servicios por defecto con IP en localhost. Debemos pasarle las IP correctas, en nuestro caso con poner la IP del servidor en todas debería ser suficiente, ya que no usamos más que el **Keystone Identity Service**:
`CONTROLLER_PUBLIC_ADDRESS=server_ip`  
`CONTROLLER_ADMIN_ADDRESS=server_ip`  
`CONTROLLER_INTERNAL_ADDRESS=server_ip`  