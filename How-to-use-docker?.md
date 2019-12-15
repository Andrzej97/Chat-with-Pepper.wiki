***
Run this command from the directory with `Dockerfile` and `docker-compose.yml`.
If building a `pepper` image fails with errors in some place, just try again. 😛 

`docker-compose run --name pepper_app app` 

after building the image and container you will be moved into the container, with our project in the working directory. Just remember to initialize the database if `Docker` system is empty yet. (`./run.sh -b`, `./run.sh -db` ) If it complains about missing collections try to run `./run.sh -b` first, it will initialize missed collection and then try with `./run.sh -db` and in the end `./run.sh -b` should run a ready bot.


to connect to running bot and start conversation you need to run: 

`docker exec -it pepper_app /bin/bash` 

then navigate to `Chat-with-Pepper` and run `./console_conversation.sh`.

***
**build image** `docker build .` // needs to be run from directory which constains docker files

**Start the containers system:**
`docker-compose up -d`  

to run container with `name` = _pepper_app_: 
`docker-compose run --name pepper_app app`

**to run the console on a running container:**
 `docker exec -it <container_name/id> /bin/bash`

delete dangling images: `docker rmi $(docker images --filter "dangling=true" -q --no-trunc) --force`
***