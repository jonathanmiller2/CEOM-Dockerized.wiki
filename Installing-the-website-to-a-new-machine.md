The EOMF website can be installed on basically any machine, so long as it has a working docker/docker-compose installation.

The process might change as either Docker or the website updates, but the general process currently is this:

1. Prepare the new host by installing [docker](https://docs.docker.com/get-docker/) and [docker-compose](https://docs.docker.com/compose/install/). This process will vary by OS. You should probably test that your docker and docker install installations work before continuing.

2. Clone this repository onto the machine.

3. Manually add the .env and .env.db files to the cloned directory. They should be placed adjacent to the docker-compose.yml and .git files, directly under the EOMF-Dockerized directory. The structure of these files is [shown here](https://github.com/jonathanmiller2/EOMF-Dockerized/wiki/Environment-File-Structure-(.env-and-.env.db)), if you do not have a copy of these environment files.

4. At this point, you may need to change some of the permissions of the project's files. This is tricky if you want to do it in an extremely secure way, but if you want to do it the simple (but probably insecure) way, then you can simply run `sudo chmod 777 -R EOMF-Dockerized/` in the parent directory that you cloned the project to. It may be possible to skip this step, but you might have issues, such as uploaded images being refused due to the lack of write access.

5. CD into the EOMF-Dockerized/ directory, and run the command `sudo docker-compose build`, followed by the command `sudo docker-compose up`.

6. Assuming that Docker starts properly, you should see a readout of the startup process that's happening in each of the containers that are needed to run the website. 

7. You can try connecting to your machine through the standard web ports. The exact web ports depend on the specification of the docker-compose.yml file. Specifically, in the nginx portion, there is a `ports` clause that shows which port inside the nginx container will be mapped to which port on the machine. Currently, it is set to 80:80, which means that port 80 on the host machine connects to port 80 in the Nginx container, which is then routed to Django according to the Nginx configuration in EOMF-Dockerized/nginx/nginx.conf.
