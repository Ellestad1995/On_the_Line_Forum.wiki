How to use docker-compose to run this app

prerequisites:
* docker
* docker-compose (version > 1.12)


Start the app:
```bash
Change the db-IP to "db" in bacend/src/db.py
cd On_the_Line_Forum/
sudo docker-compose build
sudo docker-compose up
echo "You are good to go"
```
Stop the app / this makes the app reinitialise the database creation
```bash
sudo docker-compose stop
sudo docker-compose rm
```