NOTE: This has only been tested on Linux Mint 20.2 (Ubuntu 20.04), but it should work on other Linux distributions as well.

## Install Git
```bash
sudo apt install git
```

For more information, see [Download for Linux and Unix](https://git-scm.com/download/linux).

## Clone the repo
```bash
git clone https://github.com/VocaDB/vocadb.git
cd vocadb
git submodule update --init
```

## Install Visual Studio Code
Go to https://code.visualstudio.com/ and download for Linux.

## Install .NET 7
Make sure your system installed the [.NET dependencies and requirements](https://learn.microsoft.com/en-us/dotnet/core/install/linux-ubuntu#dependencies).

Download the [dotnet-install script](https://docs.microsoft.com/en-us/dotnet/core/tools/dotnet-install-script) from https://dot.net/v1/dotnet-install.sh. When your download completes, open a terminal and run the following commands.

```bash
./dotnet-install.sh -c Current
export DOTNET_ROOT=$HOME/.dotnet
export PATH=$PATH:$HOME/.dotnet
```

You can install a specific version by altering the `-c` parameter to indicate the specific version. The following command installs .NET SDK 5.0.

```bash
./dotnet-install.sh -c 5.0
```

Verify installation by running the `dotnet` command in your terminal.
```bash
dotnet --version
```

## Install Node.js and npm
```bash
curl -fsSL https://deb.nodesource.com/setup_16.x | sudo -E bash -
sudo apt-get install -y nodejs
```

Verify installation by running the following commands in your terminal.
```bash
node --version
npm --version
```

For more information, see [Installing Node.js via package manager](https://nodejs.org/en/download/package-manager/).

## Install SQL Server

### Native installation 
See [Installation guidance for SQL Server on Linux](https://docs.microsoft.com/en-us/sql/linux/sql-server-linux-setup?view=sql-server-ver15#platforms).

### Docker
Assuming you already have a working [docker installation](https://docs.docker.com/engine/install/ubuntu/)

Create a `docker-compose.yml` file.

```yml
version: '3.9'

services:
  db:
    image: mcr.microsoft.com/mssql/server:2022-latest
    container_name: vocadb-dev-db
    environment:
      - ACCEPT_EULA=Y
      - MSSQL_SA_PASSWORD=Y0urV0c@DBStr0ngP@ssw0rd
    volumes:
      - ./db:/var/opt/mssql
      - <your other directory on host>:<some directory in container> # this is how you share files between host machine and the container
    ports:
      - 1433:1433
    cap_add:
      - SYS_PTRACE
    user: 0:0 # currently I don't know how to run without root, so I have to put 0:0 here to run with root
```

At the directory of the `docker-compose.yml` file, run `docker compose up -d` to bring up the SQL Server. The database content will be persisted in the `./db` directory in the host machine.
To stop the server, run `docker compose down`.

For more information, see [Quickstart: Run SQL Server Linux container images with Docker](https://learn.microsoft.com/en-us/sql/linux/quickstart-install-connect-docker?view=sql-server-linux-ver16&pivots=cs1-bash)

## Create a new database

### For native installation

Connect to your new SQL Server instance, and create a new database named `VocaloidSite`.

```sql
CREATE DATABASE VocaloidSite
GO
```

Download the [schema creation script](https://vocaloid.eu/vocadb/empty-mssql.sql) and run it against that database.

Example:
```bash
sqlcmd -U login_id -S localhost -d VocaloidSite -i ./empty-mssql.sql
```

### For docker container

First, connect into the docker container (assuming the `container_name` is still `vocadb-dev-db` in the `docker-compose.yml` example).

```bash
docker exec -it vocadb-dev-db bash
```

Then, **inside** the docker container, connect to the database.

```bash
/opt/mssql-tools/bin/sqlcmd -S localhost -U SA -P "Y0urV0c@DBStr0ngP@ssw0rd"
```

At this point, you can follow the [method for the native installation](#For-native-installation).

To download the schema creation script into the container, you can first download it in the host machine, Then [bind mount](https://docs.docker.com/compose/compose-file/compose-file-v3/#volumes) it into the container. Then, connect to the docker container again, and run the script against the database.

```bash
/opt/mssql-tools/bin/sqlcmd -S localhost -U SA -P "Y0urV0c@DBStr0ngP@ssw0rd" -i /where/you/mount/the/empty-mssql.sql
```

## Install FluentMigrator

Install the `dotnet-fm` tool.

```bash
dotnet tool install -g FluentMigrator.DotNet.Cli
export PATH="$PATH:$HOME/.dotnet/tools/"
```

```bash
cd ./VocaDb.Migrations
dotnet build
```

Execute the migration.

```bash
dotnet-fm migrate -p sqlserver -c "Data Source=.; Initial Catalog=VocaloidSite; Trusted_Connection=True;" -a "./bin/Debug/net472/VocaDb.Migrations.dll"
```

Connection String Example:

```
"Data Source=localhost;Initial Catalog=VocaloidSite;Integrated Security=False;User Id=AS;Password=Y0urV0c@DBStr0ngP@ssw0rd;MultipleActiveResultSets=True;"
```

If you encounter an error related to Kerberos, you may need to update the connection string with `Integrated security=false;`. 

For other errors, you may need to install the .NET 5 SDK to perform the migration. Although it should work with .NET 7.

For more information see [Starting with FluentMigrator](https://fluentmigrator.github.io/articles/quickstart.html?tabs=runner-dotnet-fm).

## Minimal configuration
See [Minimal configuration](https://github.com/VocaDB/vocadb/wiki/VocaDB-development-environment-(Windows)#minimal-configuration).

## Compiling assets
See [Compiling Assets](https://github.com/VocaDB/vocadb/wiki/VocaDB-development-environment-(Windows)#compiling-assets).

## Starting the server

```bash
cd ./VocaDbWeb
dotnet build
dotnet run
```

Visit http://localhost:5000.
