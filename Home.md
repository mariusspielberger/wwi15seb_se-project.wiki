### Sources:
- This GitHub repository.
- Docker (docker-image): <https://hub.docker.com/r/mariusspielberger/se-project/>
- Docker (docker-base-image): <https://hub.docker.com/r/mariusspielberger/se-project-base/>
- Shared GoogleDrive folder 

### Links on localhost (for the docker containers; Windows links for Docker Toolbox only; With Docker for Windows use localhost links):
- NodeRED: Linux/Mac: <http://localhost:1880/> // Windows: <http://192.168.99.100:1880/>
- Elastic search: Linux/Mac: <http://localhost:9200/> // Windows <http://192.168.99.100:9200/>
- Logstash: Linux/Mac: <http://localhost:9600> // Windows: <http://192.168.99.100:9600>
- Kibana: Linux/Mac: <http://localhost:5601/> // Windows <http://192.168.99.100:5601/>
- Kibana (status check): Linux/Mac: <http://localhost:5601/status> // Windows <http://192.168.99.100:5601/status>

---

### Single Docker Container with DockerHub => like an end user (Preferred)

1. Run the image in a container. Note again the --rm parameter which deletes the container after termination
    
    docker run --rm -ti -p 9200:9200 -p 5601:5601 -p 9500:9500 -p 9600:9600 -p 1880:1880 --name container mariusspielberger/se-project

2. You can now use the links from above to start NodeRED, Elastic and Kibana.

3. Enjoy ;)


### Take a snapshot and add it to git repo
0. remove the contents of the `snapshot` folder inside the `docker-image` folder

1. Run the image as written above

2. create the snapshot

    KIBANA: `PUT _snapshot/repo/snap { "indices" : ".kibana,logstash-*" }`

    TERMINAL: `curl -X PUT -H 'Content-Type: application/json' -d '{"indices":".kibana,logstash-*"}' localhost:9200/_snapshot/repo/snap`

3. export snapshot to git repo; therefore continue in another terminal window in your HOST machine (terminal not in the container)

   `docker cp <your-containters-name>:/usr/share/elasticsearch/snapshots <path-to-git-repo>/docker-image/snapshots`

4. add, commit and push new snapshot

   `git add .`

   `git commit -m "your message goes here"`

   `git push origin master`

5. wait for dockerhub to rebuild the container with the new snapshot automatically; so all others can enjoy

6. notify anybody about your changes ;) 


### Single Docker Container with DockerHub => developer mode with console (Preferred)

1. Run the image in a container. Note again the --rm parameter which deletes the container after termination
    
    docker run --rm -ti -p 9200:9200 -p 5601:5601 -p 9500:9500 -p 9600:9600 -p 1880:1880 --name container mariusspielberger/se-project /bin/bash

2. Inside the container give elasticsearch a try by typing ´´elasticsearch´´. If everything runs fine your good to go. If not adjust the ´´jvm.options´´ file inside the ´´config´´ folder to your desired needs.

3. Kill the former started elasticsearch using [Ctrl][C]

4. Run the startscript to get the stack running

   ./startup.sh

5. Connect to Kibana on Port 5601; to Elastic on Port 9200; To Node-RED on 1880 on your host machine. Send Data to logstash on 9500.

6. If an error occurs make sure to check out the "*.stdout.log" files in the home directory

7. Enjoy ;)