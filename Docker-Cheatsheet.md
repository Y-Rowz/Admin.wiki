Docker Cheatsheet

- docker run hello-world
- docker run -it ubuntu bash
- docker inspect <ID-ou-Name>

- docker ps
- image ps
- network ps/create

- docker container ls -a 
- docker image ls
- docker images

- docker run --name=mon-serveur-web nginx
- docker run -p80:80 --name mon-serveur-web nginx
- docker exec -it <nom-du-container> /bin/bash

- apt update / apt install <command>
- /usr/share/nginx/html/index.html
- docker container commit <nom-container> <nom-image>

