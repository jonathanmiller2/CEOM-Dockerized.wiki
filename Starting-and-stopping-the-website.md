### To stop the website
1. CD into the CEOM-Dockerized/ directory, where the docker-compose.yml file is.
2. Run the command `sudo docker-compose down`

### To start the website
1. CD into the CEOM-Dockerized/ directory, where the docker-compose.yml file is.
2. Try running the command `sudo docker-compose up`.
3. If it does not work, you may need to try running the command `sudo docker-compose build`. Then retry `sudo docker-compose up`.

### Important note:
If left unchecked, Docker will completely fill the machine's disk with unused hashes, networks, builds, and other unneeded garbage.  
To remedy this, simply run `sudo docker system prune` now and then to delete all unused Docker info.