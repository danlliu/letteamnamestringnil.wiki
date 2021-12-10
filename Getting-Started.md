# Quick Start
You will need a computer running macOS + Xcode, and a phone running iOS >= 15.

Run the following shell commands:
```sh
$ git clone https://github.com/danlliu/letteamnamestringnil.git
$ open letteamnamestringnil/letteamnamestringnil/letteamnamestringnil.xcodeproj
```

Follow the instructions at https://eecs441.eecs.umich.edu/asns/lab0-chatter-backend.html#front-end-chatter to allow your device to use our HTTPS certificate (./letteamnamestringnil/backend/django/selfsigned.cert).

## Using Your Own Backend
You will need your own AWS EC2 instance.

Follow the above steps, but don't use our certificate and make sure to change `serverUrl` in letteamnamestringnil/letteamnamestringnil/letteamnamestringnil/Store.swift to be your instance's domain name.

On the AWS instance (SSHed in), run the following command:
```sh
$ git clone https://github.com/danlliu/letteamnamestringnil.git
```
Install packages and set up a Postgres database per the instructions at https://eecs441.eecs.umich.edu/asns/lab0-chatter-backend.html#installing-packages.

In ./letteamnamestringnil/backend/django/routing/settings.py, changed `ALLOWED_HOSTS` to have your server's domain name and change `DATABASES` to have your Postgres credentials.

Set up Nginx and gunicorn to run a standard Django server in ./letteamnamestringnil/backend/django per the instructions at https://eecs441.eecs.umich.edu/asns/lab0-chatter-backend.html#django-web-framework.

You will want your Django server to use a virtual environment with all the dependencies in ./letteamnamestringnil/backend/requirements.txt installed.

Follow the instructions at https://eecs441.eecs.umich.edu/asns/lab0-chatter-backend.html#front-end-chatter to download your server's certificate to your iOS device.

# Front End

## Third-Party Dependencies

We do not plan to have any third-party dependencies on the front end at this time.

# Backend

Our backend is what is used in production to generate character sheets, analyze parties, and manage user data.

## Server Deployment
- Gunicorn
- NGINX

## Third-Party Dependencies
- Django
- TensorFlow
- NumPy
- Pandas
- SKLearn
- Tqdm
- PostgreSQL

# Machine Learning

Our machine learning engine generates models that the backend uses to generate character sheets and analyze synergy.

## Third-Party Dependencies
- TensorFlow
- NumPy
- Pandas
- SKLearn
- Tqdm
