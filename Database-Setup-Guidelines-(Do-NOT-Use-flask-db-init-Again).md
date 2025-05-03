🚫 Do NOT Run flask db init After Initial Project Setup
Once the project has been initialized with a database migration folder (migrations/), there is no need to run flask db init again.
Running it a second time may:

Overwrite or break our current migration setup

Cause migration conflicts

Disrupt other group members' environments

✅ Correct Workflow for Database Setup
Please use the following commands when working with the database:


# Apply all existing migrations to your local database
flask db upgrade

# Run the Flask development server
flask run

If you ever need to create a new migration after updating your models, use:
flask db migrate -m "Describe your change"
flask db upgrade

💡 Tip
If you're unsure about the current database state, just delete your local app.db file (or similar), and run:
flask db upgrade
It will recreate the database schema according to the latest migration scripts.

Thank you for keeping the database setup clean and consistent for everyone! 🙌