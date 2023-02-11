NOTE: This has only been tested on Linux Mint 20.2 (Ubuntu 20.04), but it should work on other Linux distributions as well.

## Install Git
```
sudo apt install git
```

For more information, see [Download for Linux and Unix](https://git-scm.com/download/linux).

## Clone the repo
```
git clone https://github.com/VocaDB/vocadb.git
git submodule update --init
```

## Install Visual Studio Code
Go to https://code.visualstudio.com/ and download for Linux.

## Install .NET 7
Make sure your system meets the [.NET dependencies and requirements](https://docs.microsoft.com/en-us/dotnet/core/install/linux).

Download the [dotnet-install script](https://docs.microsoft.com/en-us/dotnet/core/tools/dotnet-install-script) from https://dot.net/v1/dotnet-install.sh. When your download completes, open a terminal and run the following commands.

```
./dotnet-install.sh -c Current
export DOTNET_ROOT=$HOME/.dotnet
export PATH=$PATH:$HOME/.dotnet
```

You can install a specific version by altering the `-c` parameter to indicate the specific version. The following command installs .NET SDK 5.0.

```
./dotnet-install.sh -c 5.0
```

Verify installation by running the `dotnet` command in your terminal.
```
dotnet --version
```

## Install Node.js and npm
```
curl -fsSL https://deb.nodesource.com/setup_16.x | sudo -E bash -
sudo apt-get install -y nodejs
```

Verify installation by running the following commands in your terminal.
```
node --version
npm --version
```

For more information, see [Installing Node.js via package manager](https://nodejs.org/en/download/package-manager/).

## Install SQL Server
See [Installation guidance for SQL Server on Linux](https://docs.microsoft.com/en-us/sql/linux/sql-server-linux-setup?view=sql-server-ver15#platforms).

## Create a new database

Connect to your new SQL Server instance and create a new database named `VocaloidSite`.

```
CREATE DATABASE VocaloidSite
GO
```

Download the [schema creation script](https://vocaloid.eu/vocadb/empty-mssql.sql) and run it against that database.

Example:
```
sqlcmd -U login_id -S localhost -d VocaloidSite -i ./empty-mssql.sql
```

## Install FluentMigrator

Install the `dotnet-fm` tool.

```
dotnet tool install -g FluentMigrator.DotNet.Cli
export PATH="$PATH:$HOME/.dotnet/tools/"
```

```
cd ./VocaDb.Migrations
dotnet build
```

Execute the migration.

```
dotnet-fm migrate -p sqlserver -c "Data Source=.;Initial Catalog=VocaloidSite; Trusted_Connection=True;" -a "./bin/Debug/net472/VocaDb.Migrations.dll"
```

Connection String Example:

```
"Data Source=localhost;Initial Catalog=VocaloidSite;Integrated Security=False;User Id=userid;Password=password;MultipleActiveResultSets=True;"
```

If you encounter an error related to Kerberos, you may need to update the connection string with `Integrated security=false;`. 

For other errors, you may need to install the .NET 5 SDK to perform the migration.

For more information see [Starting with FluentMigrator](https://fluentmigrator.github.io/articles/quickstart.html?tabs=runner-dotnet-fm).

## Minimal configuration
See [Minimal configuration](https://github.com/VocaDB/vocadb/wiki/VocaDB-development-environment-(Windows)#minimal-configuration).

## Compiling assets
See [Compiling Assets](https://github.com/VocaDB/vocadb/wiki/VocaDB-development-environment-(Windows)#compiling-assets).

## Starting the server

```
cd ./VocaDbWeb
dotnet build
dotnet run
```

Visit http://localhost:5000.
