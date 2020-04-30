# Get the Source Code
Get the code for this project by running `git clone https://github.com/reece-berens/hackchat` in the folder you want the project to be saved in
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
ALLOWED_HOSTS=<JSON list of allowed hostnames>
OAUTH_SITE_ID=<Put as 1 for now, will fill in later>
OAUTH_HTTPS='http'
DEFAULT_CONTEXT='{"hackathon_name": "<Name of your hackathon>", "hackathon_year": <Year of your hackathon> }'
STATIC_ROOT=<Root folder for static files>
PREV_CHAT_MSGS_TO_LOAD=<Any number, suggested is 3 to 5>
TIMEZONE=America/Chicago
BANNED_WORD_FILE=<Absolute path to a file of banned words and phrases, more on this later>
BANNED_PHRASE_TIME_TO_MUTE=<Minutes to mute someone for saying a banned word or phrase, 5-10 minutes is suggested>
```