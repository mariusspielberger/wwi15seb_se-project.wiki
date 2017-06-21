### Errors and solutions:
1. docker: Error response from daemon: Conflict. The container name "/elasticsearch" is already in use by container f7478a2d724ced60c168a02626cb18676fc416c4abf236199105282e5bcf0661. You have to remove (or rename) that container to be able to reuse that name..
- Use the command docker rm <container-name> (e. g. "docker rm elasticsearch" in this example)
- Then you can execute your docker run command.