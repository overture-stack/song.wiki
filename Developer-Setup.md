## Setting up the development environment

There are two ways to set up a song-server in a development environment:
​
- As a **[Standalone Server](#standalone-song-server)** (requires dependent services)
- Or in a **[Docker environment](#docker-for-song)**

### Standalone song-server

#### Clone the Song Repository

Clone the Song repository to your local computer: https://github.com/overture-stack/SONG.git

#### Build

[JDK11](https://www.oracle.com/ca-en/java/technologies/downloads/) and [Maven3](https://maven.apache.org/download.cgi) are required to set up this service.
​
To build the song-server run the following command from the Song directory:

```bash
mvn clean install
```

#### Start the server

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
​
>**Warning:**
> This guide is meant to demonstrate the configuration and usage of SONG for development purposes and is ***not intended for production***. If you ignore this warning and use this in any public or production environment, please remember to use Spring profiles accordingly. For production, use the following profiles: **Kafka,prod,secure,score-client-cred,default**.

### Docker for Song

Several *make* targets are provided for locally deploying the dependent services using Docker. As the developer, you can replicate a live environment for **song-server** and **song-client**. Using Docker allows you to develop locally, test submissions, create manifests, publish, unpublish and test score uploads/downloads in an isolated environment.
​
For more information on the different targets, run `make help` or read the comments above each target for a description.
​
> Note:
We will need an internet connection for the *make* command, which may take several minutes to build. No external services are required for the *make* command.

#### Start song-server and all dependencies.

To start song-server and all dependencies, use the following command:
​
```bash
make clean start-song-server
```

#### Start the song-server (Mac M1 Users)

On a Mac M1 you must set the Docker BuildKit environment variable to the legacy builder.
​
```bash
DOCKER_BUILDKIT=0 make clean start-song-server
```

#### Stop song-server and clean up

To clean everything, including killing all services, maven cleaning, and removing generated files/directories, use the following command:
​
```bash
make clean
```
​
> **Warning**
Docker for Song is meant to demonstrate the configuration and usage of Song, and is ***not intended for production***. If you ignore this warning and use this in any public or production environment, please remember to change the passwords, accessKeys, and secretKeys.


## Usage

*Include basic examples of interacting with the software once the environment is set up and running on a server (or locally).*

## Contribution Guidelines

We appreciate your interest in contributing to this project! Please take the time to read and follow these guidelines before submitting your contributions. By participating in this project, you are expected to abide by the [Code of Conduct](https://github.com/overture-stack/SONG/blob/readme-update/code_of_conduct.md). Please take the time to read it carefully before contributing.

### Issues and Feature Requests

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