**NOTE:** If this is your first time installing the IDM it is recomended that you first go through the documentation and the steps of installing a bare [OpenStack Dashboard (Horizon)](http://docs.openstack.org/developer/horizon/) so you familiarize yourself with it. 

## Installation steps
The process of installing the IDM is very similiar to the one of a simple Horizon. We cover the basic steps here but for further reference or more advance coverage please head to the official documentation: http://docs.openstack.org/developer/horizon/quickstart.html  
* Install the prerequisites:  
`> sudo apt-get install git python-dev python-virtualenv libssl-dev libffi-dev` 
* Download the code and install dependencies: 
This will create a python virtual environment with all the libraries needed. Check requirements.txt if you want more details.
`> git clone https://github.com/ging/horizon.git`  
`> cd horizon`  
`> sudo python tools/install_venv.py `  
* Create the basic configuration file  
`> cp openstack_dashboard/local/local_settings.py.example openstack_dashboard/local/local_settings.py`  
* If everything went fine now you can head to the [[Configuration]] page and follow the next steps.


Para poder guardar imágenes en el servidor es necesario instalar la dependencia de Pillow en nuestro entorno. Para ello habrá que realizar el siguiente comando:

_pip install Pillow_

Además hay que incluir en la lista de requisitos (/horizon/requirements.txt) la versión de Pillow que se ha instalado.