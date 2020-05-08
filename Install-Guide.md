NOTE: This is still a work in progress
# Get the Source Code
Get the code for this project by running `git clone https://github.com/reece-berens/hackchat` in the folder you want the project to be saved in

# Install Packages
After ensuring you have at least Python 3.7.6 (older versions may work, this is the version I used during development), install required packages by running `pip install -r requirements.txt` while in the folder downloaded earlier.

# Set up Postgres Database
You will need to create a Postgres database for this project to work. More information and the installer file can be found at [the Postgres website.](https://www.postgresql.org/)

# Set Up Environment Variables
Within the `hackchat/hackchat` folder, create another folder called `env/` and place a new file there. Fill out the template found below:
```
SECRET_KEY=<Randomly generated secret key of Django app>
DEBUG=<True or False>
DB_ENGINE=django.db.backends.postgresql
DB_NAME=<Name of Postgres database>
DB_USER=<Username of Postgres database user to log into the database with>
DB_PASSWORD=<Password of the Postgres database user>
DB_HOST=<Host IP of Postgres database>
DB_PORT=<Port that the Postgres database is running on>
ALLOWED_HOSTS=<stringified JSON list of allowed hostnames>
OAUTH_SITE_ID=<Put 1 for now, this will change later>
OAUTH_HTTPS='http'
DEFAULT_CONTEXT='{"hackathon_name": "<Name of your hackathon>", "hackathon_year": <Year of your hackathon> }'
STATIC_ROOT=<Root folder for static files>
PREV_CHAT_MSGS_TO_LOAD=<Any number, suggested is 3 to 5>
TIMEZONE=America/Chicago
BANNED_WORD_FILE=<Absolute path to a file of banned words and phrases, more on this later>
BANNED_PHRASE_TIME_TO_MUTE=<Minutes to mute someone for saying a banned word or phrase, 5-10 minutes is suggested>
```
In `hackchat/settings.py` on line 17, ensure the file listed matches the file name of the environment file you created.

# Migrate Models to Database
Inside the root folder for the web server, run `python manage.py makemigrations chat hackchat mlhAuth`\
After that, run `python manage.py migrate`\
If you get an error, make sure the database information in the environment file is correct.

# Create a Superuser
Create a superuser account that will help with setting up things in the administrator panel. To do this, type in `python manage.py createsuperuser`\
Enter a username for the superuser, an e-mail address (preferably one that isn't linked to an MLH account that will be used in the chat server), and password.

# Create MLH Application
An MLH application will be needed for user log-in. Go to [the MLH website](https://my.mlh.io/docs#started) for information on creating an application.\
You will need to include the correct callback URLs in the application. They will be in the form of\
`http://<IP to access website>/accounts/MLH/login/callback/`.\
Have the Application ID and Secret Key available for the following steps.

# Administrator Page Setup
Start the server by running `python manage.py runserver` while in the server's root folder.\
Navigate to `127.0.0.1:8000/admin` in a web browser and log in with the superuser credentials from above.

## Set up MLH Login
Create a new Site by clicking on the Sites model and clicking the Add Site button in the top right corner of the page.\
Make both the Domain Name and Display Name `localhost` and then save the new Site.\
Click on the newly created site and find it's ID by looking at the URL the web browser is on. It should look like `127.0.0.1/admin/sites/site/<ID OF SITE>/change/`. You will need this ID in the next step.\
On the main admin page, select Social Applications and create a new one with the following parameters:
```
Provider: Major League Hacking
Name: MLH
Client ID: <Application ID from MLH Application created earlier>
Secret Key: <Secret Key from MLH Application created earlier>
Key: <ID from site created in the steps above>
Sites: <Move the localhost site into the Chosen Sites list>
```
Click Save to save this new Social Application.\
In the environment variable file created earlier, set OAUTH_SITE_ID to the ID of the localhost site that was created.

## Create Channels
This process can be used to create all channels, but start with a `general` channel.\
On the main admin page, click on the Channels model, then Add Channel. Give the channel a name, then choose if you want the channel to be accessible to only organizers or to anyone. Then, set the default permission status. Permissions statuses for users are listed below:
```
0 - cannot read or write messages to the channel (i.e. a normal user not being able to see an organizer only channel)
1 - can read messages of the channel, but cannot write to it (i.e. an announcements channel)
2 - can read and write messages, no @everyone permissions (i.e. a general text channel)
3 - can read and write messages, has @everyone permissions (this permission is reserved for organizers)
```
If creating an channel for only organizers, the DefaultPermissionStatus should be set to 0 since any new members should not have access to it.\
Save the channel.

## Add ChannelPermissions for Superusers
Since the superuser does not log in to the chat page through MLH, **you will need to create its ChannelPermission objects manually**. Do this in the Channel Permissions model.\
Choose the channel to create an object for, then select the email address associated with the superuser. Set the PermissionStatus to 3 (all permissions) and leave LastReadMessage as 1.

# Set up Redis Server
A Redis server is needed to assist with chat functionality. This project has been tested with Docker holding a Redis server, but other options may be available.\
[Download Docker](https://www.docker.com/) for the platform you are running the web server on.\
In a command line window, run `docker run -p 6379:6379 -d redis:5` to start the Redis server. If you need to change the port number, ensure it is changed in `hackchat/settings.py` on line 153.

# Final Setup
## Create Banned Word/Phrase List
Create a file somewhere on the computer that the web server is hosted on to hold all words and phrases that users will be muted for saying. Each word or phrase should be on its own line in the text file.

## Collect static files
Run `python manage.py collectstatic` to gather all of the static files into the folder specified by the STATIC_ROOT variable in the environment file above.

## Hosting
At this point, everything should be ready to go. You will need to decide how you would like to host your web server (local machine, in the cloud, etc.) and where the Postgres server will be hosted. Update the list of allowed hosts and database information as needed. When starting the server, you may need to run it using `python manage.py runserver 0.0.0.0:8000` to have it work on the IP address you are using for it.

# Other Administrator Page Notes
## User Model
On the administrator page, select the User model to view all users who have logged in.\
When a User is clicked on, the edit page for their object is pulled up. The settings used most often for this project are near the bottom.\
IsOrganizer represents the user's organizer status.\
MuteUntilTime represents the time when a user can send messages again. Normally leave this alone.\
PermanentMute represents if an organizer has permanently muted this user.\
MuteInstances represents how many times the user has been muted, either by saying a banned word/phrase or manually by an organizer.

## ChannelPermissions
Superusers can manually change the PermissionStatus of a user in a specific channel using the object that has the desired user and channel. 