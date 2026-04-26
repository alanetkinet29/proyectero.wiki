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

## About access control and production deployment

By default, py4web sets the application working mode as production. This means that email verification on registration is set. If the system has no email sending service available, users will not be able to receive the authentication token, as the server posts the notifications at the logging output, given that there is no working mail server. To solve this issue, there are two options:
* Disable mail verification. This is done by changing the VERIFY_EMAIL option to False in settings.py
* Configure an actual smtp server by changing the values for "email settings" in the same file

In order to restrict registration in case a mail verification is not possible, settings.py implements a REQUIRES_APPROVAL option. When set to True, user registration can be supervised by adding accounts from the py4web environment _dashboard application. The _dashboard app allows to check user approval at the db connection auth_user table.

## Application configuration and database maintainance

Since Projectero is a py4web application. You can perform app and db maintainance from the deployed py4web environment; the dashboard should be accesible at `http://<site's location>/_dashboard`. The py4web dashboard comes with an online file editor you could use in case you need to change values at settings.py or other similar tasks.
For the database administration, the dashboard provides an easy to use grid for making CRUD and record search operations.
The py4web dashboard is explained at [the py4web documentation](https://www.py4web.com/_documentation/static/en/chapter-04.html)