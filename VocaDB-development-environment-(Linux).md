NOTE: This has only been tested on Linux Mint 20.2 (Ubuntu 20.04), but it should work on other Linux distributions as well.

## Install Git
```
sudo apt install git
```

For more information, see [Download for Linux and Unix](https://git-scm.com/download/linux).

## Clone the repo
```
git clone https://github.com/VocaDB/vocadb.git
```

## Install Visual Studio Code
Go to https://code.visualstudio.com/ and download for Linux.

## Install .NET 6
Make sure your system meets the [.NET dependencies and requirements](https://docs.microsoft.com/en-us/dotnet/core/install/linux).

Download [.NET 6.0 SDK](https://dotnet.microsoft.com/download/dotnet/thank-you/sdk-6.0.100-rc.2-linux-x64-binaries). When your download completes, open a terminal and run the following commands.

```
mkdir -p $HOME/dotnet && tar zxf dotnet-sdk-6.0.100-rc.2.21505.57-linux-x64.tar.gz -C $HOME/dotnet
export DOTNET_ROOT=$HOME/dotnet
export PATH=$PATH:$HOME/dotnet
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

## Install FluentMigrator

Install the `dotnet-fm` tool.

```
dotnet tool install -g FluentMigrator.DotNet.Cli
```

```
cd ./VocaDb.Migration
dotnet build
```

Execute the migration.

```
dotnet-fm migrate -p sqlserver -c "Data Source=.;Initial Catalog=VocaloidSite; Trusted_Connection=True;" -a "./bin/Debug/net472/VocaDb.Migrations.dll"
```

If you encounter an error related to Kerberos, you may need to update the connection string with ```Integrated security=false;```. 

For other errors, you may need to install the .NET 5 SDK to perform the migration.

For more information see [Starting with FluentMigrator](https://fluentmigrator.github.io/articles/quickstart.html?tabs=runner-dotnet-fm).

## Minimal configuration
See [Minimal configuration](https://github.com/VocaDB/vocadb/wiki/VocaDB-development-environment-(Windows)#minimal-configuration).

## Compiling assets
See [Compiling Assets](https://github.com/VocaDB/vocadb/wiki/VocaDB-development-environment-(Windows)#compiling-assets).

## Starting the server

```
cd ./VocaDbWeb
dotnet run
```

Visit https://localhost:5000.
