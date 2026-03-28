# The Proyectero administrator manual

## How to deploy Proyectero for your organization

_Note: this is an architecture agnostic how-to. The recipe may vary according to the actual platform and/or web server._

**Step one:** make sure you have a working instance of the [py4web](https://www.py4web.com) framework. The official instructions for installing are available at [the py4web framework docs](https://www.py4web.com/_documentation/static/en/chapter-03.html). There are different recipes for running a development server locally or else deployment in server shared space (Pythonanywhere), containers or dedicated servers.

If everything went ok, you should have a route in your user space to a _**.../py4web/apps**_ folder

**Step two:** create a _proyectero_ folder in _py4web/apps_ and unzip the [project repository files](https://github.com/alanetkinet29/proyectero/archive/refs/heads/main.zip) into it. As alternative, you can download the [proyectero py4web app installer]() and install the app from the built-in py4web _dashboard app, following these steps:

* Download the py4web.app.proyectero.zip file from the last Proyectero release at [project's releases](https://github.com/alanetkinet29/proyectero/releases)
* Open the py4web _dashboard app in your browser: the _dashboard application is covered in [this page](https://www.py4web.com/_documentation/static/en/chapter-04.html)
* Choose to upload an app as shown in [this page](https://www.py4web.com/_documentation/static/en/chapter-05.html#copying-the-scaffold-app) and select the py4web.app.proyectero.zip file in your system. Make shure you fill the first field with the project name ("proyectero"), unless you want to change the string of the entry point for accessing the application; also, you must choose the "New app" and "Upload" options in the popup form
* Open the "Browse" dialog to upload the file, select the downloaded .zip file and accept to upload the app to the py4web environment

_Note: the caveat of this approach is that the app implements a SQLite database by default, for standalone applications and development purposes._

From then on, you should have a working copy of Proyectero available at https://_site's URL_/proyectero

## Connecting your proyectero application to a database engine in production

To work with a database connection other than default's SQLite database, you have to change the settings.py file at apps/proyectero folder. Go to the line with the DB_URI = ... option and change with the proper database connection string, as documented in [this py4web doc](https://www.py4web.com/_documentation/static/en/chapter-07.html#connection-strings-the-uri-parameter); you should have this information to properly connect to your system deployment:

* Which database engine is implemented (MySQL, PostgreSQL)
* Database service location (URL)
* Port reserved for the database connection
* If user authentication required, username and password
* Other stuff for particular cases (token, options)