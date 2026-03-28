# The Proyectero administrator manual

## How to deploy Proyectero in your own service

_Note: this is an architecture agnostic how-to. The recipe may vary according to the actual platform and/or web server._

**Step one:** make sure you have a working instance of the [py4web](https://www.py4web.com) framework. The official instructions for installing are available at [the py4web framework docs](https://www.py4web.com/_documentation/static/en/chapter-03.html). There are different recipes for running a development server locally or else deployment in server shared space (Pythonanywhere), containers or dedicated servers.

If everything went ok, you should have a route in your user space to a _**.../py4web/apps**_ folder

**Step two:** create a _proyectero_ folder in _py4web/apps_ and unzip the [project repository files](https://github.com/alanetkinet29/proyectero/archive/refs/heads/main.zip) into it. As alternative, you can download the [proyectero py4web app installer]() and install the app from the built-in py4web _dashboard app [as explained here](https://www.py4web.com/_documentation/static/en/chapter-05.html#copying-the-scaffold-app); the caveat of this approach is that the app implements a SQLite database by default, for standalone applications and development purposes-
