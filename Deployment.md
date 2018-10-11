# Deployment
Currently the deployment of this service is being done manually. Any deployment has to be requested to Rene Enriquez but this fact will be changed in the next future where an automated pipeline will be created.

## Do you want to deploy it by yourself?
If you want to execute a deployment on your own you will need to follow the next steps:

1. Ask for a BpmKey.pem keys to Rene Enriquez
2. Connect to the instance from your computer using the command `ssh -i /path/to/key/BpmKey.pem ec2-user@ec2-35-175-27-192.compute-1.amazonaws.com`
3. Stop the docker running docker container
3.1 Find the running container using the following command:
```
docker ps -a

CONTAINER ID        IMAGE                                                                 ...
5132f8d3fddc        524819651720.dkr.ecr.us-east-1.amazonaws.com/bpm-edge-server:latest   ...
```
3.2 Stop the container
```
docker stop 5132f8d3fddc
```
3.3 Remove the container
```
docker rm 5132f8d3fddc
```
3.4 Remove the image
```
docker rmi 524819651720.dkr.ecr.us-east-1.amazonaws.com/bpm-edge-server:latest
```
4. Download and run the latest version of the docker image
```
docker run -p 9081:9081 -e "SPRING_PROFILES_ACTIVE=aws"  -d 524819651720.dkr.ecr.us-east-1.amazonaws.com/bpm-edge-server:latest
```