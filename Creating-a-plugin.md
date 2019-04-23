The plugin architecture is incomplete, but in development. Currently you can specify which scripts and stylesheets to import for the client side but that's as far as it goes, soon full templates will be included... 

In the mean time, API can be added by creating a self-contained cherrypy serveable object like so.

HTML will soon be added by the "templates" class member, but until then there's no way to add HTML to the core template. It can be added with javascript, and this is preferred. Eventually we intend to use frontend and backend templates, where backend templates are served to the frontend and can use data to generate themselves, and the frontend generates the rest of the UI based on the live readings. 
```
import cherrypy
from API import APIPluginInterface

__plugin__ = "MySensorAPI"
__plugin_version__ = "0.1"


class MySensorAPI(APIPluginInterface):
    api_path = "/api/sensor_xoxo"
    api_config = {
        '/': {
            'request.dispatch': cherrypy.dispatch.MethodDispatcher(),
            'tools.json_in.on': True,
            'tools.json_out.on': True
        }
    }

    scripts = [
        {
            "src": "Javascript/sensor-xoxo.js"
        }
    ]
    styles = [
        {
            "rel": "stylesheet",
            "type": "text/css",
            "href": "CSS/sensor-xoxo.css"
        }
    ]

    def __init__(self, server):
        super(MySensorAPI, self).__init__(server)

    def GET(self, **params):
        with open('/proc/devices/sensor-xoxo') as f:
            val = int(f.read())
        return {
            "sensor-xoxo": val
        }
```