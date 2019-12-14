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
to run:   docker-compose run --name pepper_app app

***
it works! 😄 
`docker-compose run --name pepper_app app`

`docker exec -it pepper_app /bin/bash`