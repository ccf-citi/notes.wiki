# Pre-requisites

## AWS EC2

The cBioPortal [docs](https://docs.cbioportal.org/2.1-deployment/hardware-requirements) suggest using `r5.xlarge instance with 32 GB and 4 vCPUs`. I follow this and also use 32 Gb of disk storage. I will likely need to increase this as I download and import more studies.

## Docker

Docker is not setup on a standard EC2 instance so it must be installed. I used the instructions below.

```
sudo apt-get remove docker docker-engine docker.io containers runc
sudo apt-get update && sudo apt-get install apt-transport-https ca-certificates curl gnupg-agent software-properties-common
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable"
sudo apt-get update && sudo apt-get install docker-ce docker-ce-cli containerd.io
sudo usermod -aG docker $USER
sudo apt install docker-compose
```

_Exit the current shell and return with a new shell._

```
$ docker ps
CONTAINER ID        IMAGE               COMMAND             CREATED             STATUS              PORTS               NAMES
```

It seems to work well.

# Deploy with Docker

Using `r5.xlarge` instance on EC2 as suggested by cBioPortal docs. I have attached security groups for ports 80, 443, 8080.

I tried to use the standard docker install [instructions](https://docs.cbioportal.org/2.1.1-deploy-with-docker-recommended/docker) but I was getting issues when loading data. I figured this was because there was a missing step with seeding or initializing the db or loader.

I was able to get passed the original issue with loading data. The issue was a bad `seed.sql.qz` file. There are a few options to fix this. One option is to run both `init` script; the other option is to use the `seed-cbioportal_hg19_v2.7.3.sql.gz` file either by naming it `seed.sql.gz` or by making the switch in the `docker-compose.yml` file.

```
./init.sh
./init_hg38.sh
```

With this change, the database will load the dataset that is pulled down during initialization.

Still, I have reached another impasse. The backend has some issue getting access to the database.

```
'@'172.24.0.5' (using password: YES) Access denied for user 'cbio_user
```

Thoughts on this:
 - it could be that the host does not match (localhost != 172.24.0.5) and that causes the denial
 - or it could be that there is a stray ' in the username.

See [issue](https://github.com/cBioPortal/cbioportal/issues/7886) on the cBioPortal GitHub repo for the latest on this effort.

# Build from Source

There are a few reasons to build from source. First, I have not been able to properly deploy the dockerized version so this is the next avenue to try. Next, there are a few features that we would like to use that are not available with the dockerized deployment (i.e. new gene panels, authentication). Finally, if we want to make any changes to the instance, we will likely need to make changes to the source and build from there.

## Maven

The following install did not work.

```
sudo apt-get install maven
```

Though this one did work.

```
sudo apt update
sudo apt install maven
```

## Prepare the log4j.properties File

> But you must update the following lines with paths that make sense for the systems your build should target.

I am not sure what _my build target_ is so I am leaving this untouched.

## mySQL

I had an issue logging in to the mysql console so I used a [guide](https://stackoverflow.com/questions/33991228/what-is-the-default-root-pasword-for-mysql-5-7/50305285#50305285) on Stack Overflow.

```
$ sudo apt install mysql-server
$ sudo cat /etc/mysql/debian.cnf
# take the user and pass from that output
$ mysql -u <user> -p
Password: <pass>
mysql> USE mysql
mysql> SELECT User, Host, plugin FROM mysql.user;
+------------------+-----------+-----------------------+
| User             | Host      | plugin                |
+------------------+-----------+-----------------------+
| root             | localhost | auth_socket           |
| mysql.session    | localhost | mysql_native_password |
| mysql.sys        | localhost | mysql_native_password |
| debian-sys-maint | localhost | mysql_native_password |
+------------------+-----------+-----------------------+
4 rows in set (0.00 sec)

mysql> UPDATE user SET plugin='mysql_native_password' WHERE User='root';
mysql> COMMIT;
mysql> UPDATE mysql.user SET authentication_string=PASSWORD('new_password') where user='root';
mysql> FLUSH PRIVILEGES;
mysql> COMMIT;  // When you don't have auto-commit switched on
mysql> EXIT
# May need to restart the mysql service here
$ mysql -u root -p
```

Once the `root` user has access to the database, return to the guide to create the databases and user for cBioPortal.

## Building With Maven

> To compile the cBioPortal source code, move into the source directory and run the following maven command:

It seemed like I was in the wrong directory when I moved into `src/` so I stepped back to `cbioportal/` and everything worked fine.

## Import the cBioPortal Seed Database

This goes smoothly. I am skipping the optional parts for now.

I am using the `hg19_v2.7.3` seed version.

## Session Service With MongoDB

Since a default EC2 instance does not come with MongoDB installed, I am using the following install [instructions](https://docs.mongodb.com/manual/tutorial/install-mongodb-on-ubuntu/).

```
sudo apt remove mongodb
sudo apt remove mongodb-org
sudo apt purge mongodb
sudo apt autoremove
wget -qO - https://www.mongodb.org/static/pgp/server-4.4.asc | sudo apt-key add -
echo "deb [ arch=amd64,arm64 ] https://repo.mongodb.org/apt/ubuntu bionic/mongodb-org/4.4 multiverse" | sudo tee /etc/apt/sources.list.d/mongodb-org-4.4.list
sudo apt-get update
sudo apt-get install -y mongodb-org
``` 

Then to start the mongo daemon.

```
sudo systemctl start mongod
```

I did not have any luck building the session service from source. There are lots of errors while building the service and I don't know how to debug them.

I reverted to the Dockerized install (which requires Docker to be installed).

Some testing of the API:

```
$ curl -H "Content-Type: application/json" -X POST http://ec2-3-131-169-234.us-east-2.compute.amazonaws.com:8080/api/sessions/msk_portal/main_session --data '{"title": "my main portal session", "description": "this is an example"}'
{"id":"5f6a1b7ee4b0a8a0af4e890d"}

$ curl -H "Content-Type: application/json" http://ec2-3-131-169-234.us-east-2.compute.amazonaws.com:8080/api/sessions/msk_portal/main_session
[{"id":"5f6a1b7ee4b0a8a0af4e890d","data":{"title":"my main portal session","description":"this is an example"},"source":"msk_portal","type":"main_session"}]

$ curl -H "Content-Type: application/json" -X PUT http://ec2-3-131-169-234.us-east-2.compute.amazonaws.com:8080/api/sessions/msk_portal/main_session/5f6a1b7ee4b0a8a0af4e890d --data '{"title": "my main portal session", "description": "this is an example that has been updated"}'

$ curl -H "Content-Type: application/json" http://ec2-3-131-169-234.us-east-2.compute.amazonaws.com:8080/api/sessions/msk_portal/main_session
[{"id":"5f6a1b7ee4b0a8a0af4e890d","data":{"title":"my main portal session","description":"this is an example that has been updated"},"source":"msk_portal","type":"main_session"}]%
```

_Not using any authentication at this time._

It is important to change the port on which this is running. It is not obvious at this stage, but in the next stage, the backend runs at 8080 and both services cannot run on the same host. To change the ports, one must
 - change the ports in the docker compose file,
 - and add the `SERVER_PORT` environment variable.

```
...
    ports:
      - "8090:8090"
    environment:
      - SERVER_PORT=8090
...
```

## Backend

In the properties file, I have set the session service source to `portal` as a generic stand in.

```
session.service.url=http://localhost:8090/session_service/api/sessions/portal/
```

Running with an authentication service was not working so I used the command without one.

```
java -jar -Dauthenticate=noauthsessionservice portal/target/dependency/webapp-runner.jar portal/target/cbioportal.war
```

## Loading Data

I am looking to load some data here but the scripts require `JAVA_HOME` to be set.

```
export JAVA_HOME=/usr/lib/jvm/default-java
```

This works well and I can add the gene panel data.

Next, I try to validate the example dataset but it fails.

```
Traceback (most recent call last):
  File "./validateData.py", line 5435, in <module>
    exit_status = main_validate(parsed_args)
  File "./validateData.py", line 5413, in main_validate
    validate_study(study_dir, portal_instance, logger, relaxed_mode, strict_maf_checks)
  File "./validateData.py", line 5263, in validate_study
    validateStudyTags(tags_file_path, logger=logger)
  File "./validateData.py", line 4768, in validateStudyTags
    parsedYaml = yaml.load(stream, Loader=yaml.FullLoader)
AttributeError: module 'yaml' has no attribute 'FullLoader'
```

It turns out that the Python installed does not have the right `yaml` version. I will create a virtual environment with Anaconda for cBioPortal.

```
certifi==2020.6.20
chardet==3.0.4
idna==2.10
PyYAML==5.3.1
requests==2.24.0
urllib3==1.25.10
```

After setting up conda, creating and venv and installing the dependencies, I was able to run the validator.

```
...
Validation of study succeeded with warnings.
```

I attempted to load data into the database but was halted by an error. Apparently the versions of the database did not match.

```
Data loading step using /home/ubuntu/cbioportal/scripts/target/scripts-3.4.12-2-g304b957b4-SNAPSHOT.jar

Checked DB schema version: (expected: 2.12.6) (found: 2.7.3)
Error, probably due to this version of the portal being out of sync with the database. Run the database migration script located at CBIOPORTAL_SRC/core/src/main/scripts/migrate_db.py before continuing.
!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!
Error occurred during data loading step. Please fix the problem and run this again to make sure study is completely loaded.
```

To run the migration script, though, there are a few installs to complete. See additional [documentation](https://github.com/cBioPortal/cbioportal/blob/master/docs/Updating-your-cBioPortal-installation.md#running-the-migration-script).

```
sudo apt-get install python3-dev default-libmysqlclient-dev
pip install mysqlclient
```

There is a funny error on the first invocation but that can be easily fixed.

```
$ python migrate_db.py --properties-file $PORTAL_HOME/portal.properties --sql $PORTAL_HOME/db-scripts/src/main/resources/migration.sql
Invalid host config 'localhost:3306' in properties file. If you want to specify a port on local host use '127.0.0.1' instead of 'localhost'
```

The migration seems to have worked; loading the study goes smoothly after this.

## Running Instance

At this time, I do not have a very good way of leaving the portal running while I am not on the box. I have developed a brief hack that should work for the time being. This hack involves running the backend with a `nohup` command, meaning no hang up. This will ensure that the process continues to run even after the session is terminated.

```
nohup java -jar -Dauthenticate=noauthsessionservice portal/target/dependency/webapp-runner.jar portal/target/cbioportal.war &
```

To stop the process, just enter the box, find the PID using `ps -ex` and run a `kill` command for the PID.

## User Authentication

I would like to trial a simple authentication scheme. I will use the instructions for [SAML and OneLogin](https://docs.cbioportal.org/2.2-authorization-and-authentication/authenticating-users-via-saml).

After having issues with locating the SAML metadata in the classpath, I found that after files have been added to the `portal/src/main/resources/` directory, they must be included in the war. This means that one must re-build the backend service. Changes to `portal.properties`, however, do not require the war to be rebuilt.

```
mvn -DskipTests clean install
```


