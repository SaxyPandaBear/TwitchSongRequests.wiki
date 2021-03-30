This section details the technology that is used in developing, testing, and deploying this project, as well as how you can get started

## Software development environment
I (_SaxyPandaBear_) code almost exclusively on JetBrains IDEs - namely IntelliJ. The project includes the `.idea` folder, with project configuration baked in, so it should be simple to set up with IntelliJ. I also do most of my coding on a MacBook Pro, though this is partly because I tend to travel a lot on the weekends (when I would have the most free time to code on personal projects), and mostly because I am not able to get Docker on my personal Windows desktop.

## Tech used (a non-exhaustive list, most likely)
* Gradle 6+
* Docker
* Java 8
* Scala 2.12
* Angular 10+ (and the CLI)
* NPM (which comes with some version of NodeJS - using 12+)
* AWS components (Lambda, EC2, SQS, DynamoDB, etc)
* [AWS CDK](https://aws.amazon.com/cdk/)
* [Localstack](https://github.com/localstack/localstack)
* Python3.8+
* [Pipenv](https://pypi.org/project/pipenv/)

> If you're curious about particular libraries used, check the `build.gradle` files for the Scala projects, or the `package.json` for the JS ones, or the Pipfile for Python stuff.

## Getting set up
The first thing you need to do is to clone the repo:
```bash
git clone https://github.com/SaxyPandaBear/TwitchSongRequests.git # or through SSH
cd TwitchSongRequests
```

In order to configure this project properly, you will need access to a [Spotify Developer](https://developer.spotify.com/dashboard) credential, and a [Twitch Developer](https://dev.twitch.tv/console) credential. Both of these can be created for free by creating accounts with those respective services.

> TODO: finish this

## Running the project
### Running individual modules locally

There's some cobwebs here, but ideally, you would run `gradle :{module}:run` where `module` is the sub-project, such as `queue-song-lambda`. This should only work if it makes sense to run that module standalone (this is not necessarily the case for something like an event-based workflow).

> TODO: finish this

### Running the whole project

I haven't figured out how to get localstack to start as part of the Gradle task for orchestrating the project, but if someone figures it out, feel free to make a PR for it.

Until then, this project expects localstack to already be running locally at `localhost:4566`. This can be done easily in a separate terminal by running:
```bash
pipenv run localstack start
```
I've tried running this in the background, i.e.: `localstack start &`, but trying to start another task afterwards causes localstack to exit. Not sure what to do about this. It is possible that the only way to get it working in the background is using the `docker-compose` (the localstack docker-compose file is located in the root project).

Executing `gradle runLocalService` should orchestrate the start-up processes for the service, including bootstrapping the applications to connect localstack services to have a fully functional ecosystem on your dev environment. Note that this is not the same as running `gradle run`, which would call the `run` task from each of the child modules.

> TODO: write this magic orchestration

## Testing
### Testing individual modules
Run `gradle :{module}:test`, where `module` is the sub-project, such as `queue-song-lambda`.

### Testing the whole project
Each of the modules should have a `test` task configured, so just running `gradle test` should test all of the modules.

## Deployment
I don't know, man.

### Lambdas
Run `gradle packageZip` to package all of the Lambda zip files, or package a specific module by running `gradle {module}:packageZip`

> TODO: all of this