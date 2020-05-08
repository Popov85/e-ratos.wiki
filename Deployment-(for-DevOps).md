#### Hardware config:
Varies depending on the scale of your organization: quantity of simultaneous users and quantity of questions.
E.g. for an organization of 10000 concurrent students, and staff of 500 people with questions base of 500000+, 
minimal requirement is the following:
- RAM 16Gb, with heap size > 8Gb;
- Single quad core CPU;

#### Docker-compose deployment:
* Install Docker [doc](https://docs.docker.com/engine/install/ubuntu/);
* Install Docker Compose [doc](https://docs.docker.com/compose/install/);
* On the server, create a folder _ratos3_ and copy there docker-compose.yaml [here](https://github.com/Popov85/ratos3/blob/master/docker-compose.yaml) and create folders _database_, _sql_ and _redis_ inside it;
* On the server, put sql [scripts](https://github.com/Popov85/ratos3/tree/master/src/main/resources/script) to init the DB into folder sql (docker will execute all the files with .sql extension);
* On the server, put into _redis_ folder redis config with password;
* On the server, create a folder _logs_ where all the logs will be stored during the e-RATOS runtime;
* Being inside folder ratos3, invoke the following command: `docker-compose up -d`
* Wait until the app is up (check /department).
