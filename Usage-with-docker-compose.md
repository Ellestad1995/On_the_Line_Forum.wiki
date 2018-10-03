How to use docker-compose to run this app

prerequisites:
* docker                          --> [Here](https://docs.docker.com/install/)
* docker-compose (version > 1.12) --> [Here](https://docs.docker.com/compose/install/)


Start the app:
(make sure docker is running)
```bash
cd On_the_Line_Forum/
sudo docker-compose build
sudo docker-compose up
```
Wait for one minute... <br>
...The forum can now be found at this [URL](http://127.0.0.1:5000/)
<br>
<br>

Stop the app / this makes the docker machine recreate the database
```bash
sudo docker-compose stop
sudo docker-compose rm
```