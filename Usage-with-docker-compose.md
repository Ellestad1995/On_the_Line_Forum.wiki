How to use docker-compose to run this app

prerequisites:
* docker
* docker-compose


Start the app:
```bash
cd On_the_Line_Forum/
sudo docker-compose build
sudo docker-compose up
```
Stop the app / this makes the app reinitialise the database creation
```bash
sudo docker-compose stop
sudo docker-compose rm
```


Misc / tmp:
```txt
Change the db-IP to "db"
```