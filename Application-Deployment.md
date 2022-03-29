# Application Deployment

## Application Folder Structure

```
ParticleCounter
 ┣ app
 ┣ utility
 ┣ .dockerignore
 ┣ .env.template
 ┣ .gitignore
 ┣ amd64.Dockerfile
 ┣ app.py
 ┣ arm32v7.Dockerfile
 ┣ CHANGELOG.md
 ┣ docker-compose.amd64.build.yml
 ┣ docker-compose.arm32v7.build.yml
 ┣ docker-compose.yml
 ┣ README.md
 ┗ requirements.txt
```

## Creating .env File

The application uses a `.env` file that contains application secrets so it is not checked into source control. Copy the template `.env.template` file into `.env` and then update the key values.

Specifically, add in the username and password for the SQL authentication account for the `SQLALCHEMY_DATABASE_URI` variable.

## Running Application On Host

For running the web application on Windows 10, you will be using `SQL Server Native Client 11.0` driver, so use the following and rename username, password and server.
```
SQLALCHEMY_DATABASE_URI=mssql+pyodbc://{username}:{password}@{server}/ParticleCounter?driver=SQL+Server+Native+Client+11.0
```

> Note: You can comment out a line in the `.env` file by adding a `#` at the beginning line and vice versa.

Run the program by using the following command:

```console
python .\app.py
```

Go to the following address to see if the web server is working. The default port is `5000`.

```
http://localhost:5000
```

## Running Application in Docker for Desktop

### Docker Image Build

There are two sets of `Dockerfile` and `docker-compose.yml`. One set targets `amd64` CPU like the Windows 10 cmputer.

```
amd64.Dockerfile
docker-compose.amd64.build.yml
```

Another set targets `arm32v7` CPU like the one on the Raspberry Pi 3B/3B+.

```
arm32v7.Dockerfile
docker-compose.arm32v7.build.yml
```

On the Windows 10 computer, Docker image build will use the first set targeting `amd64`.

To build the application into an image, use the following command in command prompt or Powershell while Docker for Desktop is running.

```console
docker-compose -f .\docker-compose.amd64.build.yml build particlecounter
```

Use the following command to check that there is now a `particlecounter` image. It may take some time to download the `python` image from internet and build the custom image with the web application.

```console
docker image ls
```

### Running Application in Docker

You can run the `particlecounter` image using the following:

```console
docker-compose -f .\docker-compose.amd64.build.yml up -d
```

> Note: You're technically rebuilding the image, but docker should sense that nothing has changed since you previously built the `particlecounter` image, so it should reuse the cached version.

Go to the following address to see if the web server is working. The port has been configured to be `11111`.

```
http://localhost:11111
```

To remove the running container, use the following command:

```console
docker-compose -f .\docker-compose.amd64.build.yml down
```

## Running Application in Docker on Raspberry Pi

On the Raspberry Pi, Docker image build will use the second set targeting `arm32v7`.

```
arm32v7.Dockerfile
docker-compose.arm32v7.build.yml
```

To build the application into an image, use the following command on Raspberry Pi (or within SSH session).

```bash
docker-compose -f .\docker-compose.arm32v7.build.yml build particlecounter
```

> Note: Docker needs to be able to access the internet to download apt and python packages.

Use the following command to check that there is now a `particlecounter` image. It may take some time to download the `python` image from internet and build the custom image with the web application.

```bash
docker image ls
```

Tag the `particlecounter` image with a custom tag so it can be pushed to the custom registry on `192.168.1.114`. This is why the registry service needed to be active on the docker swarm.

```bash
docker tag particlecounter 192.168.1.114:5001/particlecounter
docker push 192.168.1.114:5001/particlecounter
```

Deploy the web application to docker swarm:

```bash
docker stack deploy -c docker-compose.yml particlecounter
```

> Note: Inside `docker-compose.yml`, you will find that the image it uses is `192.168.1.114:5001/particlecounter:latest`. This exactly matches with the custom tag that was just pushed to the custom registry on `192.168.1.114:5001`.

You can now check the status of the `particlecounter` service using:

```bash
docker service ls
```