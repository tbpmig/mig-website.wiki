# Development Workflow
In order to maintain a stable website for users while allowing for debugging the website development process employs separate development and production environments. 

## Production Environment
This is the actual webserver environment running apache and all that jazz. Development should not be done on this machine. Due to the nature of the split in environments, there are some functions (e.g. OAuth handshakes) that can only be usefully debugged on the live server. This should be kept to a minimum where possible, and only done at non-peak hours (late at night, during breaks) when needed. 

The production environment uses
* Apache: For serving webpages
* Postgres: For database
* Umich Cosign: For authentication
* Other third party applications noted in the requirements

## Development Environment
The development environment is set up by cloning the database and the repository into your personal computer. You'll need to create a new local_settings.py file to override things like DEBUG, and the like. Development is done here and later synced to the actual server. This prevents data issues, downtime, and other issues.

The dev environment uses:
* Django dev-server: For serving webpages--A bare-bones local-host webserver that reloads code when there are changes. Simple and well suited for dev.
* Postgres: For database
* A kludge for authentication: In the local_settings.py file you specify the uniqname you want to be cosigned with and it will skip that and log you in as that user on login. This is to bypass cosign which won't work in dev and to allow you to examine the website from multiple users' perspectives.

## Update Worklow
1. Make changes to the codebase
2. Verify that everything works in the dev server. Test from multiple users perspective, make sure permissions are correct, etc. make small changes at a time
3. Unit test: _currently unsupported_ This should happen eventually
4. If you changed the model definitions for any model you'll need to run the makemigrations function on that app (you likely had to do this to update the dev db anyways--at this point making changes from the postgres environment directly should be considered deprecated).
5. If you need to manipulate any data on the website (e.g. you added a new model and you want to specify some initial data, specify that in the updates.py file (you should do this in the dev server first to ensure that it works error-free)
6. Commit+Push/Sync changes to the source
7. At the next deployment time, ssh into the server and run the deploy_updates.sh script. This will update the codebase, run any db migrations, execute the updates specified in (5), and re-sync static files.
8. **CLEAR OUT ANY UPDATES IN updates.py**: While the update script will only run updates.py if there have been changes, it is good practice to reset this after you have run your updates. It also significantly reduces the possibility of data loss/corruption if something goes wrong in the script.

**Note:** The correct time to clear updates.py is after you sync with the server. Up until that point, you should continue adding to the file.
