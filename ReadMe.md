Cartoonstagram is an Instragram clone built with the following software: Node Python SQLAlchemy Flask React Redux PostgresSQL AWS

Clone the repository from the main branch (link directly below)

git clone https://github.com/Willy-Git-Man/Cartoonstagram
CD into root of project and install project dependencies

pipenv install --dev -r dev-requirements.txt && pipenv install -r requirements.txt
Create a .env file in the root of your project and add the following lines into the file:

SECRET_KEY=<your-secret-key-value>
DATABASE_URL=postgresql://<your-database-user>>:<your-user-password>>@localhost/<your-database-name>>
Setup your PostgreSQL user, password and database and make sure it matches your .env file. Use the following commands in your terminal:

A. psql - Enter psql command line
B. CREATE USER <your-database-user> WITH PASSWORD '<your-user-password>';
C. CREATE DATABASE <your-database-name> WITH OWNER <your-database-user>
D. /q - Exit psql command line
Get into your pipenv shell, migrate your database, seed your database, and run your flask app

pipenv shell
flask db upgrade
flask seed all
flask run
Open up a second terminal, and cd into react-app directory. Use npm install to install required dependecies from package.json

npm install
Run the server using npm start in the second terminal. The default server runs on localhost:3000. Navigate to localhost:3000 in your browser (if it does not open automatically)

npm start
Login to the site using the demo user, or sign up for you own account, and explore the site!