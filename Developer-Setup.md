## Table of Contents

- [Setting up the development environment](#Setting-up-the-development-enviorment)
    - [Standalone song-server](#Standaline-song--server)
    - [Docker for Song](#Docker-for-Song)
- [Usage](#Usage)
    - [Using Docker for Song](#Standaline-song--server)
    - [Using Java SDK for Song](#Using-Java-SDK-for-Song)
    - [Using Java song-client](#Using-Java-song--client)
    - [Using Python SDK for Song](#Using-Python-SDK-for-Song)
    - [Song GO Client](#Song-GO-client)

# Setting up the development environment

There are two ways to set up a song-server in a development environment:
​
- As a **[Standalone Server](#standalone-song-server)** (requires dependent services)
- Or in a **[Docker environment](#docker-for-song)**

## Standalone song-server

### Clone the Song Repository

Clone the Song repository to your local computer:

```bash
git clone https://github.com/overture-stack/SONG.git
```

### Build

[JDK11](https://www.oracle.com/ca-en/java/technologies/downloads/) and [Maven3](https://maven.apache.org/download.cgi) are required to set up this service.
​
To build the song-server run the following command from the Song directory:

```bash
mvn clean install
```

### Start the server

Before running your song-server, ensure that your local machine is connected and running the following dependent services:
​
- Song database (default localhost:5432)
- Kafka (default localhost:9092)
- *If the secure Spring profile is enabled,* Ego server is required 
- *If the *score-client-cred* Spring profile is enabled* the Score server is required 
​
The default configuration can be found in ./application.yml.
​
Run the following command to start the song-server:
​
```bash
cd song-server/
mvn spring-boot:run -Dspring-boot.run.profiles=noSecurityDev,kafka
```
>**Warning:**
> This guide is meant to demonstrate the configuration and usage of SONG for development purposes and is ***not intended for production***. If you ignore this warning and use this in any public or production environment, please remember to use Spring profiles accordingly. For production, use the following profiles: **Kafka,prod,secure,score-client-cred,default**.

### Docker for Song

Several *make* targets are provided for locally deploying the dependent services using Docker. As the developer, you can replicate a live environment for **song-server** and **song-client**. Using Docker allows you to develop locally, test submissions, create manifests, publish, unpublish and test score uploads/downloads in an isolated environment.
​
For more information on the different targets, run `make help` or read the comments above each target for a description.
​
> Note:
We will need an internet connection for the *make* command, which may take several minutes to build. No external services are required for the *make* command.

### Start song-server and all dependencies.

To start song-server and all dependencies, use the following command:
​
```bash
make clean start-song-server
```

### Start the song-server (Mac M1 Users)

On a Mac M1 you must set the Docker BuildKit environment variable to the legacy builder.
​
```bash
DOCKER_BUILDKIT=0 make clean start-song-server
```

### Stop song-server and clean up

To clean everything, including killing all services, maven cleaning, and removing generated files/directories, use the following command:
​
```bash
make clean
```
​
> **Warning**
Docker for Song is meant to demonstrate the configuration and usage of Song, and is ***not intended for production***. If you ignore this warning and use this in any public or production environment, please remember to change the passwords, accessKeys, and secretKeys.


# Usage

The API Documentation for the Song server is documented by Swagger Docs and can be accessed locally through the following URL: http://localhost:8080/swagger-ui.html


## Using Docker for Song

The **score-client** and **song-client** are command line tools for local communication with the **score-server** and **song-server**, respectively.


### Debugging with IntelliJ

To enable remote debugging of a running docker container in IntelliJ, use the **song-client** container, which exposes a JVM debug port. Create a remote debug profile with the following configuration:

```yaml
Host: localhost
Port: 5005
Use module classpath: song-client
```

To debug the **song-server**, create a remote debug profile in Intellij with the following configuration:

```yaml
Host: localhost
Port: 5006
Use module classpath: song-server
```



### Testing running dependencies

Song provides several `make` targets for locally testing the running dependencies in Docker.

#### Ping Score server

Command:

```bash
make _ping_score_server
```

Expected response:

```
http://object-storage:9000/oicr.icgc.test/data/heliograph?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Date=20230328T182314Z&X-Amz-SignedHeaders=host&X-Amz-Expires=299&X-Amz-Credential=minio%2F20230328%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Signature=efa7dac7efe9f6120ebfb6c143067e057ff3500443ff5c732e4709cad74f0cd2
```

#### Ping Song server

Command:

```bash
make _ping_song_server
```

Expected response:

```
true
```

#### Test Song Database

Command:

```bash
make _ping_song_db
```

Expected response:

```
 ?column?
----------
        1
(1 row)
```

#### Test Object Storage

Command:

```bash
make _setup-object-storage
```

Expected response:

```
upload: ../score-data/heliograph to s3://oicr.icgc.test/data/heliograph
```

### Testing Submissions

Song also provides `make` targets for testing submissions and publication states. 
#### Upload data files to cloud storage


Command:


```bash
make test-score-upload


# for Mac M1 use the following
DOCKER_BUILDKIT=0 make test-score-upload
```


Expected response:


```
Uploading object: '/data/submit/example.vcf.gz.idx' using the object id 2a54c4f5-9f37-511c-bb31-de4e6c9e7926
100% [##################################################]  Parts: 1/1, Checksum: 100%, Write/sec: 0B/s, Read/sec: 0B/s
Finalizing...
Total execution time:         3.277 s
Total bytes read    :               0
Total bytes written :              25
Upload completed
Uploading object: '/data/submit/example.vcf.gz' using the object id 8d4d29ae-e9b8-521e-b531-c51930024b0e
100% [##################################################]  Parts: 1/1, Checksum: 100%, Write/sec: 3.9K/s, Read/sec: 0B/s
Finalizing...
Total execution time:         3.148 s
Total bytes read    :               0
Total bytes written :              52
Upload completed
```


#### Publish the analysis


Command:


```bash
make test-publish
```


Expected response:


```
AnalysisId 7b70d598-ec9b-4019-b0d5-98ec9b50199f successfully published
```


#### Unpublish the analysis


Command:


```bash
make test-unpublish
```


Expected response:


```
AnalysisId 7b70d598-ec9b-4019-b0d5-98ec9b50199f successfully unpublished
```






## Using Java SDK for Song
The Song Java SDK is a tool that makes it easier for developers interact with a Song server in their own applications. This tool let you perform various operations, such as submitting a payload, publishing and unpublishing analysis.

To get started with the Song Java SDK, you can import the `song-java-sdk.jar` distribution file, or add it as a dependency in your Java application using Maven.

If you are adding it as a Maven dependency, use the following code in your project's `pom.xml` file:

```xml
<dependency>
  <groupId>bio.overture</groupId>
  <artifactId>song-java-sdk</artifactId>
  <version>SONG_JAVA_SDK_VERSION</version>
</dependency>
```

Once the dependency is imported, you can start using all the classes and interfaces provided by Song SDK in your project.

You may start providing the Song Server details and Access token using following Rest Client configuration and creating a Toolbox object.

```java
 RestClientConfig restClientConfig =
     DefaultRestClientConfig.builder()
         .serverUrl(SONG_SERVER_URL)
         .accessToken(ACCESS_TOKEN)
         .build();

 Toolbox toolbox = Toolbox.createToolbox(restClientConfig);
```

After providing above configuration you can initialize a Song API object.

```java
SongApi songApi = toolbox.getSongApi();
```

_SongApi_ exposes all the methods to interact with Song server.

To check the status of Song server you can use:

```java
System.out.println("isAlive:" + songApi.isAlive());
```

To retrieve an Analysis by ID use:

```java
System.out.println("Analysis data:" + songApi.getAnalysis(STUDY_ID, ANALYSIS_ID));
```



## Using Java song-client
The Java song-client is a Java CLI tool that communicates with a **song-server** using the **song-java-sdk**.


To compile the **song-client** go to the `song-client/` folder and run `mvn clean package`, this will generate a **-dist.tar.gz** file located in the `target/` folder.


After extracting the distribution file, **song-client** can be configured via the _./conf/application.yml_ file.


Alternatively, the client can be configured through environment variables, which take precedence over the _application.yml_ config. For example, to run the **song-client** config command using environment variables could be done via:


```bash
CLIENT_SERVER_URL=http://localhost:8080 \
CLIENT_STUDY_ID=ABC123 \
CLIENT_PROGRAM_NAME=sing \
CLIENT_DEBUG=true \
CLIENT_ACCESS_TOKEN=myAccessToken \
./bin/sing config
```


Run `./bin/sing help` to find more commands.






## Using Python SDK for Song

The Song REST client is a Python module that allows you to interact with a Song server through Python with minimal coding effort. It lets you submit payloads, publish, unpublish analyses, and more. From there, you can use the power of Python to process and analyze the data within those objects as you see fit.

The official SONG Python SDK is publically hosted on [PyPi](https://pypi.python.org/pypi/overture-song)

Python 3.6 or higher is required.

1. To get started, create your Python project and install song using pip:

```bash
pip install overture-song
```

2. Create an `ApiConfig` object. This object contains the configuration needed to interact with the Song API.

```python
from overture_song.model import ApiConfig
api_config = ApiConfig(SONG_SERVER_URL, STUDY_ID, ACCESS_TOKEN)
```

Please replace `SONG_SERVER_URL` with the SONG server you want to connect to, `STUDY_ID` with the Study ID which you want to read/modify data to, and `ACCESS_TOKEN` with a valid access token to prove to SONG server that you're allowed to read or make changes.

For more information about access token refer to: https://song-docs.readthedocs.io/en/develop/sdk/old_tutorial.html#getting-daco-access

3. Next, import and configure the API client:

```python
from overture_song.client import Api
api = Api(api_config)
```

4. As a sanity check, ensure that the server is running:

```python
api.isAlive()
```

For more info go to: https://song-docs.readthedocs.io/en/develop/sdk/python/python_sdk.html#song-python-sdk-ref




## Song GO client



### Getting the program
If your computer runs Linux or MacOS, download a pre-built binary from [here](https://artifacts.oicr.on.ca/artifactory/webapp/#/artifacts/browse/tree/General/overture-binaries).


Choose the version that matches your operating system, and download it. To verify the installation, type `song-go-client help`. If it gives you a screen full of help text, the program is working, and your installation is complete.


If you are running an operating system that isn't Mac or Linux or prefer to compile the client yourself, you can compile it using `go build`. It will package the client into a **song-go-client** executable file.




### Configuration
To connect to the Song server, upload data, and make changes to a study, you need to configure your **song-go-client** providing the following information:


- The URL of the Song server that you want to upload to.
- The name of the study that you're uploading data for.
- An access token from the authentication service that your Song server is using. This is essentially a password that the system uses to know that you're authorized to modify the study. Keep it private and don't share it!


From the command line, run `./song-go-client configure`. It will display the current configuration settings and the name of the file in which they are stored.


```
Showing configuration for config file '/Users/lrivera/.song.yaml'
accessToken: <mySecretAccessToken>
songURL: http://localhost:8080/
study: ABC123
```


You can edit that file with any text editor, or type `./song-go-client configure --edit` and fill in the values when prompted.




### Using the GO Client


#### Check Song Server status
To check the Song server status run the following command:

```bash
./song-go-client status
```

Expected Response:

```
true
```

#### Submit a metadata payload

First, a metadata payload must be prepared. The payload must conform to an analysis_type that has been registered as a schema. For help with creating or updating schemas please see the [Dynamic Schemas](https://www.overture.bio/documentation/song/user-guide/schema) documentation.

Example files can be found in the [github](https://github.com/overture-stack/SONG/blob/develop/song-go-client/example/exampleVariantCall.json) repository.

Once you have formatted the payload correctly, use the **song-go-client** submit command to upload the payload.

Command:

```bash
./song-go-client submit exampleVariantCall.json
```

The response will contain the analysisId auto generated:

```
{"analysisId":"469f92a5-a78d-46a7-9f92-a5a78d36a7f8","status":"OK"}
```

#### Search analysis by ID


To search for the submitted analysis and observe that the field analysisState is set to UNPUBLISHED:

```bash
./song-go-client search -a <analysisId>
```

The response will contain the analysis if found.

For more information, go to: https://github.com/overture-stack/SONG/tree/develop/song-go-client


# Contribution Guidelines

We appreciate your interest in contributing to this project! Please take the time to read and follow these guidelines before submitting your contributions. By participating in this project, you are expected to abide by the [Code of Conduct](https://github.com/overture-stack/SONG/blob/readme-update/code_of_conduct.md). Please take the time to read it carefully before contributing.

## Issues and Feature Requests

Before opening a new issue or feature request, please check if a similar one already exists. If so, please add a comment to the existing issue instead of creating a new one. When submitting an issue or feature request, please include a detailed description of the problem or feature you would like to see, along with any relevant code, error messages, or screenshots. This will help us better understand the issue and respond more efficiently.

### Pull Requests

We welcome and encourage pull requests from the community. 

**Before submitting a pull request, please ensure your code follows these guidelines:**

- The code should be well-documented and readable.
- The code should be tested.
- Pull requests should be accompanied by a clear description of the changes made and why they are necessary.

**To get started contributing to the Overture-Stack, follow these steps:**

1. Fork the repository.
2. Clone your forked repository to your local machine.
3. Create a new branch for your changes.
4. Make your changes and commit them.
5. Push your changes to your forked repository.
6. Create a pull request to the main repository.

**When submitting a pull request, please follow these steps:**

1. Fork the repository and create a new branch for your changes.
2. Make your changes, commit them, and push them to your branch.
3. Create a pull request detailing your changes and why they are necessary.

We use GitHub issues and pull requests for communication-related to code changes. For general discussion, feel free to join our [slack channel](http://slack.overture.bio/).

Thank you for contributing to Overture-Stack!

## License information

Overture-Stack is licensed under the GNU Affero General Public License v3.0. This license is a copyleft license that ensures that any modifications or improvements made to the software are released under the same license. The GNU AGPLv3.0 is similar to the GNU GPL v3.0, but includes an additional clause that covers the use of the software over a network.

In summary, the AGPLv3.0 requires any user that provides the software as a service over a network to make the corresponding source code available under the same license. This ensures that the source code of the software is always available for anyone using it, even if they are using it over a network.

By contributing to the Overture-Stack project, you agree to release your contributions under the GNU AGPLv3.0 license. If you do not agree to this, please do not contribute to the project.

You can find a copy of the full license text [linked here](https://github.com/overture-stack/SONG/blob/develop/LICENSE).

If you have any questions or concerns about the license you can contact us at [contact@overture.bio](mailto:contact@overture.bio) or through our [slack channel](http://slack.overture.bio/).
