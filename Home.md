### Sources:
- This GitHub repository.
- Docker (docker-image): <https://hub.docker.com/r/mariusspielberger/se-project/>
- Docker (docker-base-image): <https://hub.docker.com/r/mariusspielberger/se-project-base/>
- Shared GoogleDrive folder 

### Links on localhost (for the docker containers):
- NodeRED: Linux/Mac: <http://localhost:1880/> // Windows: <http://192.168.99.100:1880/>
- Elastic search: Linux/Mac: <http://localhost:9200/> // Windows <http://192.168.99.100:9200/>
- Kibana: Linux/Mac: <http://localhost:5601/> // Windows <http://192.168.99.100:5601/>
- Kibana (status check): Linux/Mac: <http://localhost:5601/status> // Windows <http://192.168.99.100:5601/status>

### Single Docker Container with DockerHub => like an end user (Preferred)

1. Run the image in a container. Note again the --rm parameter which deletes the container after termination
    
    docker run --rm -ti -p 9200:9200 -p 5601:5601 -p 9500:9500 -p 1880:1880 --name container mariusspielberger/se-project

2. Connect to Kibana on Port 5601; to Elastic on Port 9200; To Node-RED on 1880 on your host machine. Send Data to logstash on 9500.

3. Enjoy ;)

### Single Docker Container with DockerHub => developer mode with console (Preferred)

1. Run the image in a container. Note again the --rm parameter which deletes the container after termination
    
    docker run --rm -ti -p 9200:9200 -p 5601:5601 -p 9500:9500 -p 1880:1880 --name container mariusspielberger/se-project /bin/bash

2. Inside the container give elasticsearch a try by typing ´´elasticsearch´´. If everything runs fine your good to go. If not adjust the ´´jvm.options´´ file inside the ´´config´´ folder to your desired needs.

3. Kill the former started elasticsearch using [Ctrl][C]

4. Run the startscript to get the stack running

   ./startup.sh

5. Connect to Kibana on Port 5601; to Elastic on Port 9200; To Node-RED on 1880 on your host machine. Send Data to logstash on 9500.

6. If an error occurs make sure to check out the "*.stdout.log" files in the home directory

7. Enjoy ;)

### Errors and solutions:
1. docker: Error response from daemon: Conflict. The container name "/elasticsearch" is already in use by container f7478a2d724ced60c168a02626cb18676fc416c4abf236199105282e5bcf0661. You have to remove (or rename) that container to be able to reuse that name..
- Use the command docker rm <container-name> (e. g. "docker rm elasticsearch" in this example)
- Then you can execute your docker run command.