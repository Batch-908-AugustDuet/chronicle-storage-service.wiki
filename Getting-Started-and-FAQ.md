# Welcome to the Chronicle Storage Service Wiki!

Before continuing, make sure you have read the included [README.md](https://github.com/Batch-908-AugustDuet/chronicle-storage-service/blob/main/README.md) file and completed all pre-requisite setup.

## Getting Started

1) Check your dependencies and plugins and reload Maven if you have just cloned your repository. This should ensure everything you need is added.
2) Ensure that you have added the firebase-service-credentials.json to your local repo under resources and that it is ignored.
3) You will need to create an account (DO NOT USE ACTUAL LOGIN CREDENTIALS YOU NORMALLY USE) when you login to the front end on localhost:4200 for the first time. This will create a user in the account on Google Firebase which will allow you make requests.

## FAQ

#### I keep getting `Error running 'ClassName': Command line is too long. Shorten command line for ClassName.`

> To fix this issue, click the link with the Class name in the event log and then select
>  `JAR manifest -java -cp classpath.jar className [args]`
> ![errorfix1](https://user-images.githubusercontent.com/63379551/103927042-c3f1c000-50e7-11eb-851a-4f292e3119eb.png)



