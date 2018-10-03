The Edge Server has been implemented using [Netflix Zuul](https://github.com/Netflix/zuul) which uses filters to work. Once a merge to master happens a new docker image is created and store in Amazon ECR `524819651720.dkr.ecr.us-east-1.amazonaws.com/bpm-edge-server:latest` (Check .travis.yml file).

Currently this server is deployed using AWS EC2 using the following URL which is associate to an Elastic IP:

```
http://ec2-35-175-27-192.compute-1.amazonaws.com:9081/
```

All the incoming requests are intended to be handled by this Edge Server, currently there is a CORS filter implemented so you don't have to write your own filter as part your Microservice but use this Edge Server. 

# Integrating a Microservice
If you are using Spring Boot you only need to include the following entry as part of the application.properties file of this project:

```
zuul.routes.{your-service-name}.url=http://{your-service-ip}:{your-service-port}
```

After this change, you can request the endpoint using the following URL:

```
http://ec2-35-175-27-192.compute-1.amazonaws.com:9081/{your-service-name}/
```

For example, if your endpoint is http://your-service-ip:port/foo, the same endpoint will be available in this URL using the Edge Server:

```
http://ec2-35-175-27-192.compute-1.amazonaws.com:9081/{your-service-name}/foo
```

If frameworks different to Spring Boot want to be integrated a research should be done and documented here. 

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
docker run -p 9081:9081 -d 524819651720.dkr.ecr.us-east-1.amazonaws.com/bpm-edge-server:latest
```