### DEPRECATED - Important: This wiki documentation is deprecated. Please use the documentation included in the [main README of this project](https://github.com/ging/fiware-idm/blob/master/README.md)

### NOTE:  
If you are planning to use this Horizon as the front-end for FIWARE Identity Manager in combination with its [Keystone back-end](https://github.com/ging/keystone/wiki) take a look at this other project for automatic installation, configuration and sample data utilities https://github.com/ging/idm_deployment

***

If this is your first time installing the IdM it is recomended that you first go through the documentation and the steps of installing a bare [OpenStack Dashboard (Horizon)](http://docs.openstack.org/developer/horizon/) so you familiarize yourself with it. 

## Installation steps
The process of installing the IdM is very similiar to the one of a simple Horizon. We cover the basic steps here but for further reference or more advance coverage please head to the official documentation: http://docs.openstack.org/developer/horizon/quickstart.html  
This instalation steps are tested for Ubuntu 14. The IdM has also been succesfully installed in a Mac OS 10.8 .  

**IMPORTANT NOTE:** To be able to log into the IdM you will need a working Keystone backend. If you also want to use it's features you will need our custom Keystone distribution. You can find how to install it the [project wiki](https://github.com/ging/keystone/wiki)  

* Install the prerequisites:  
`> sudo apt-get install git python-dev python-virtualenv libssl-dev libffi-dev libjpeg8-dev`   
_NOTE: libjpeg8-dev is added as a requirement for [Pillow](https://pillow.readthedocs.org/index.html). Currently we use Pillow 2.6.1 but the jpeg library version or dependencies might change for future versions, please check https://pillow.readthedocs.org/installation.html#external-libraries_  
* Download the code and install dependencies: 
This will create a python virtual environment with all the libraries needed. Check requirements.txt if you want more details.  
`> git clone https://github.com/ging/horizon.git`  
`> cd horizon`  
install the venv  
`> sudo python tools/install_venv.py `  
* Create the basic configuration file  
`> cp openstack_dashboard/local/local_settings.py.example openstack_dashboard/local/local_settings.py`  
* If everything went fine now you can head to the [[Configuration guide]] page and follow the next steps.  
* To start a development server, check [[Running a development server]]


