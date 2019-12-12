Welcome to the CarWashSystem wiki!

## Environment

- **Server**: .NET Core 3.1 + C# 8.0 (_the app can work with MSSQL 2017_)
- **Web**: NodeJS 12
- **Mobile**: Xcode 11.3 + iOS 13.3 + Swift 5.1

## Colors

The following list of types is based on Element UI color characteristics:

| Type  | Color Code | Color |
| :---: | :---: | :---:|
| **Primary** | `#631D76` | ![#631D76](https://placehold.it/15/631D76/000000?text=+) |
| **Success** | `#60992D` | ![#60992D](https://placehold.it/15/60992D/000000?text=+) |
| **Warning** | `#E56D44` | ![#E56D44](https://placehold.it/15/E56D44/000000?text=+) |
| **Danger** | `#B22345` | ![#B22345](https://placehold.it/15/B22345/000000?text=+) |
| **Info** | `#4A58B5` | ![#4A58B5](https://placehold.it/15/4A58B5/000000?text=+) |

## Database

The Database server is prepared as Docker container. Super administrator input data:

> **Username**: sa
>
> **Password**: <2019!Pass>

### Build

Using Docker and Docker Compose to build the DB server container:

```console
# with cache
user@host:CarWashSystem$ docker-compose build

# without cache
user@host:CarWashSystem$ docker-compose build --no-cache
```

### Launch

To launch the container:

```console
# with output
user@host:CarWashSystem$ docker-compose up
```

**or**

```console
# without output
user@host:CarWashSystem$ docker-compose up -d
```

### Stop

To stop the DB server container (to do that if you will not use the container):

```console
user@host:CarWashSystem$ docker-compose down
```

All data will not removed after restarts. By this reason, if you want to clear the server fully, you should to execute the following commands:

```console
# stopping the container before
user@host:CarWashSystem$ docker-compose down

# you can check all existed volumes if it's needed
user@host:CarWashSystem$ docker volume ls

# apparently Docker created the volume container with 'carwashsystem_cws-mssql-data' name that should be removed
user@host:CarWashSystem$ docker volume rm carwashsystem_cws-mssql-data 
```

### Migrations

To open the project solution in the one of IDEs and to launch `Database` module project. If you want to upgrade all (when the DB is empty), you should execute program with `up` program argument or w/o it. For downgrading to use program with `down` program argument. Also you can clarify the version of migration as the second paramater of program (necessarily to specify the first parameter – `up` or `down`). Such versions are described into each C# file into `Migrations` folder of the module.