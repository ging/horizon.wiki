Podemos hacerlos con el IdM directamente o con un horizon normal primero para asegurarnos de que funciona.  
Pasos para instalar y poner a correr un horizon básico : http://docs.openstack.org/developer/horizon/quickstart.html  
El IdM se instala igual salvo que hacemos el clone de este repo y que algunos settings extra. Una vez tengamos las dependencias básicas instaladas y las librerias descargadas en el venv podemos ir a [[Configuración]]

Para poder guardar imágenes en el servidor es necesario instalar la dependencia de Pillow en nuestro entorno. Para ello habrá que realizar el siguiente comando:

_pip install Pillow_

Además hay que incluir en la lista de requisitos (/horizon/requirements.txt) la versión de Pillow que se ha instalado.