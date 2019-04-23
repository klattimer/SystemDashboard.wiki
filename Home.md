# About SystemDashboard

SystemDashboard is a lightweight python application running on cherrypy to provide a rich, detailed, useful system monitor running over the web. It is intended to work on all platforms where python is ported, with various features being platform specific. 

## Getting started

### Installation

At the minute installation is limited to pip and virtualenv 

`SystemDashboard$ virtualenv -p python3 venv`
`SystemDashboard$ source venv/bin/activate`
`(venv) SystemDashboard$ pip install -r requirements.txt`
`(venv) SystemDashboard$ python app.py`

### Configuration

A config file can be included in the application root folder to provide various options

`{`
   `"host": "0.0.0.0",`
   `"port": 8080,`
   `"theme": "dark"`
`}`