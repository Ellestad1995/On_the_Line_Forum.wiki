How to use docker-compose to run this app

prerequisites:
* docker                          --> [Here](https://docs.docker.com/install/)
* docker-compose (version > 1.12) --> [Here](https://docs.docker.com/compose/install/)


Start the app:
```bash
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