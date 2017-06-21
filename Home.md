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

### Single Docker Container

1. clone Git repo ;)
2. Build base image; Navigate with cd inside the "docker-base-image" folder inside the repo. Then build using the command below. Note the --rm option is important to auto replace the base-image with possible newer versions. Its also very important to not have any typos in the name!

    docker build --rm -t docker-base-image .

2. Build the configured image; Navigate to the "docker-image" folder inside the repo. Then build using the command below
    
    docker build --rm -t docker-image .

3. Run the image in a container. Note again the --rm parameter which deletes the container after termination
    
    docker run --rm -ti -p 9200:9200 -p 5601:5601 -p 9500:9500 -p 1880:1880 --name container docker-image /bin/bash

4. Inside the container give elasticsearch a try by typing ´´elasticsearch´´. If everything runs fine your good to go. If not adjust the ´´jvm.options´´ file inside the ´´config´´ folder to your desired needs.

5. Kill the former started elasticsearch using [Ctrl][C]

6. Run the startscript to get the stack running

   ./startup.sh

6. Connect to Kibana on Port 5601; to Elastic on Port 9200; To Node-RED on 1880 on your host machine. Send Data to logstash on 9500.

7. If an error occurs make sure to check out the "*.stdout.log" files in the home directory

8. Enjoy ;)

### Steps to start all necessary tools (until the final docker container is developed):
1. Start NodeRED via console.
- Command: sudo node-red (on unix).
2. Start Elastic search via another console.
- Command: docker run -p 9200:9200 -p 9300:9300 -it -h elasticsearch --name elasticsearch elasticsearch
3. Start Kibana via another console.
- Command: docker run -p 5601:5601 -h kibana --name kibana --link elasticsearch:elasticsearch kibana
4. Start Logstash via another console.
- You have to change the directory (via cd command) to the GoogleDrive folder "SEII-Project_Big-data/internal/4_Programming/3_Logstash-Files".
- Then you can use this command: docker run -p 9500:9500 -h logstash --name logstash --link elasticsearch:elasticsearch -it --rm -v "$PWD":/config-dir logstash -f /config-dir/logstash-twitter.conf
5. Configure NodeRED.
- Like shown in the screenshot in the GoogleDrive folder under "SEII-Project_Big-data/internal/4_Programming/4_Node-red-configuration/Configuration.png", you have to configure the Twitter account and the connection to logstash.
- Double klick on the twitter node and add your Twitter account. In the "for"-field you could insert hashtags you want to search for (e. g. #trump,#Trump). Click on "Done".
- Double klick on the TCP out node and select the type "Connect to" with port "9500" at host "localhost". Click on "Done".
6. Go to Kibana (<http://localhost:5601/app/kibana>) and make sure that the "Time-field name" is "@timestamp". After that you can click on "Create".
7. Click on "Discover" in Kibana to get the posts.
8. Have fun while developing ;)

### Errors and solutions:
1. docker: Error response from daemon: Conflict. The container name "/elasticsearch" is already in use by container f7478a2d724ced60c168a02626cb18676fc416c4abf236199105282e5bcf0661. You have to remove (or rename) that container to be able to reuse that name..
- Use the command docker rm <container-name> (e. g. "docker rm elasticsearch" in this example)
- Then you can execute your docker run command.