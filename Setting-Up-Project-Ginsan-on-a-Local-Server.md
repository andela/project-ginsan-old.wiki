# Setting Up Project Ginsan on a Local Server
## Steps for Getting Project Ginsan to run locally
-   Make sure Node JS is installed in your system. To check your node version, use
``` 
node -v
```
- To run ginsan, it is recommended that you use ruby 2.3.0.
- Open your terminal and navigate to the directory where you wish to have the project cloned. Clone the *Project Ginsan* repo using this command:
```
git clone https://github.com/andela/project-ginsan
```
- Navigate to the *Project Ginsan* directory: 
```
cd project-ginsan
```
- Install the project dependencies: 
```
npm install
```
-   **Note**: Running of the app gem may fail if you do not have a local mongo db instance. Instructions on how to install *MongoDB* can be found [here](https://www.digitalocean.com/community/tutorials/how-to-install-mongodb-on-ubuntu-14-04)

- Make sure the mongo server is already running. This can be done using the command:
```
service mongo start
```
- Setup the database using 
```
use $db_name
```

- Connect the db to your mongoose client
add the url of your local mongodb instance to the project

change the all.js file in the env directory to resemble:
```
db: process.env.MONGO_HQ || $local_db_url
```
- Start the express server: 
```
npm start
```
- Open your browser and go to *[http://localhost:3000]()* to view the local site.


