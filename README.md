# AirBnB Clone v2: MySQL Storage, Deployment and Flask

The second stage of a student project that builds a clone of the AirBnB website. The first stage was a command-line console that saved objects to a JSON file. This version adds a MySQL storage engine built with SQLAlchemy, scripts that prepare web servers and deploy static files to them, and a set of Flask pages.

This repository is a fork of [justinmajetich/AirBnB_clone](https://github.com/justinmajetich/AirBnB_clone). It contains work by several people. See [Authors and contributions](#authors-and-contributions) for who wrote what.

## Contents

- [What this version adds](#what-this-version-adds)
- [How it works](#how-it-works)
- [Data model](#data-model)
- [Getting started](#getting-started)
- [Using the console](#using-the-console)
- [Using MySQL storage](#using-mysql-storage)
- [Flask pages](#flask-pages)
- [Deployment scripts](#deployment-scripts)
- [Project structure](#project-structure)
- [Tests](#tests)
- [Scope](#scope)
- [Concepts practised](#concepts-practised)
- [Authors and contributions](#authors-and-contributions)
- [Original project README](#original-project-readme)

## What this version adds

| Part | Description | Files |
| --- | --- | --- |
| MySQL storage | A second storage engine, selected with an environment variable | [`models/engine/db_storage.py`](models/engine/db_storage.py) |
| Object creation with attributes | `create State name="California"` sets attributes when the object is created | [`console.py`](console.py) |
| Database setup | SQL scripts that create the development and test databases and users | [`setup_mysql_dev.sql`](setup_mysql_dev.sql), [`setup_mysql_test.sql`](setup_mysql_test.sql) |
| Server setup | A Bash script that installs Nginx and prepares the release folders | [`0-setup_web_static.sh`](0-setup_web_static.sh) |
| Deployment | Fabric scripts that package the static site and release it to the servers | [`3-deploy_web_static.py`](3-deploy_web_static.py) |
| Web pages | Flask routes and Jinja2 templates | [`web_flask/`](web_flask) |

## How it works

Both storage engines offer the same methods: `all`, `new`, `save`, `delete`, `reload` and `close`. When the `models` package is imported, it reads `HBNB_TYPE_STORAGE` and creates one of them.

```mermaid
flowchart TD
    A[console.py] --> M[models package]
    W[Flask database pages] --> M
    M --> Q{HBNB_TYPE_STORAGE}
    Q -->|db| D[DBStorage]
    Q -->|any other value or unset| F[FileStorage]
    D --> S[(MySQL)]
    F --> J[file.json]
```

## Data model

All classes inherit `id`, `created_at` and `updated_at` from `BaseModel`.

| Class | Table | Main attributes | Relationships |
| --- | --- | --- | --- |
| `State` | `states` | `name` | Has many cities |
| `City` | `cities` | `name`, `state_id` | Belongs to a state, has many places |
| `User` | `users` | `email`, `password`, `first_name`, `last_name` | Has many places and reviews |
| `Place` | `places` | `name`, `description`, `number_rooms`, `number_bathrooms`, `max_guest`, `price_by_night`, `latitude`, `longitude` | Belongs to a city and a user, has many reviews and amenities |
| `Review` | `reviews` | `text`, `place_id`, `user_id` | Belongs to a place and a user |
| `Amenity` | `amenities` | `name` | Linked to places through the `place_amenity` table |

## Getting started

The console and Flask instructions below were checked with Python 3.8, SQLAlchemy 2.0.23, Flask 3.0.0, mysqlclient 2.2.7 and MySQL 8.0.

```bash
git clone https://github.com/M-Elysee/AirBnB_clone_v2.git
cd AirBnB_clone_v2
python3 -m venv venv
source venv/bin/activate
pip install SQLAlchemy==2.0.23 Flask==3.0.0
```

MySQL storage also needs `mysqlclient`, which requires the MySQL client development files on your system:

```bash
pip install mysqlclient==2.2.7
```

## Using the console

Without any environment variables, the console saves objects to `file.json`. The repository includes a `file.json` with some sample objects.

```bash
./console.py
```

| Command | Usage |
| --- | --- |
| `create` | `create <class> <attribute>=<value> ...` |
| `show` | `show <class> <id>` or `<class>.show("<id>")` |
| `all` | `all`, `all <class>` or `<class>.all()` |
| `count` | `count <class>` or `<class>.count()` |
| `update` | `update <class> <id> <attribute> "<value>"` or `<class>.update("<id>", {<attributes>})` |
| `destroy` | `destroy <class> <id>` or `<class>.destroy("<id>")` |
| `help` | `help` or `help <command>` |
| `quit` | `quit`, or press Ctrl+D |

When you create an object, text values go in double quotes, with underscores in place of spaces. Values without quotes are read as integers or decimals, and any other value is skipped.

Example session, starting with no saved objects. The `show` output is shortened:

```text
(hbnb) create State name="California"
27e18c1c-d393-4721-a8a6-a835f0da2076
(hbnb) create Place name="My_little_house" number_rooms=4 latitude=37.773972
e217349e-9a24-4489-a791-4bb7f60f6116
(hbnb) State.count()
1
(hbnb) update State 27e18c1c-d393-4721-a8a6-a835f0da2076 name "Nevada"
(hbnb) State.show("27e18c1c-d393-4721-a8a6-a835f0da2076")
[State] (27e18c1c-d393-4721-a8a6-a835f0da2076) {... 'name': 'Nevada'}
(hbnb) destroy State 27e18c1c-d393-4721-a8a6-a835f0da2076
(hbnb) show State 27e18c1c-d393-4721-a8a6-a835f0da2076
** no instance found **
(hbnb) quit
```

## Using MySQL storage

Create the development database and user on a local MySQL server:

```bash
mysql -u root -p < setup_mysql_dev.sql
```

Then start the console with these variables. The password is the one set in `setup_mysql_dev.sql`, which is meant for local development only.

```bash
HBNB_TYPE_STORAGE=db HBNB_MYSQL_HOST=localhost HBNB_MYSQL_DB=hbnb_dev_db \
HBNB_MYSQL_USER=hbnb_dev HBNB_MYSQL_PWD=<password> ./console.py
```

| Variable | Purpose |
| --- | --- |
| `HBNB_TYPE_STORAGE` | `db` selects MySQL. Any other value selects the JSON file |
| `HBNB_MYSQL_HOST`, `HBNB_MYSQL_DB` | Server address and database name |
| `HBNB_MYSQL_USER`, `HBNB_MYSQL_PWD` | Database user and password |
| `HBNB_ENV` | `test` drops all tables at startup, so use it only with the test database |

The tables are created automatically at startup:

```text
(hbnb) create State name="California"
(hbnb) all State
```

## Flask pages

Each script in [`web_flask/`](web_flask) is a small application that listens on port 5000. The scripts build on each other, so the last route exercise includes all the earlier routes:

```bash
python3 web_flask/6-number_odd_or_even.py
```

| Route | Response |
| --- | --- |
| `/` | `Hello HBNB!` |
| `/hbnb` | `HBNB` |
| `/c/<text>` | `C` followed by the text, for example `/c/is_fun` gives `C is fun` |
| `/python/<text>` | `Python` followed by the text, `is cool` by default |
| `/number/<n>` | `89 is a number`, only when `n` is an integer |
| `/number_template/<n>` | An HTML page showing the number |
| `/number_odd_or_even/<n>` | An HTML page stating whether the number is odd or even |

The next scripts connect templates to the storage engine:

| Script | Route | Template content |
| --- | --- | --- |
| `7-states_list.py` | `/states_list` | All states |
| `8-cities_by_states.py` | `/cities_by_states` | All states with their cities |
| `9-states.py` | `/states`, `/states/<state_id>` | All states, or one state with its cities |
| `10-hbnb_filters.py` | `/hbnb_filters` | The search filters with states, cities and amenities |

These pages need MySQL storage. Load the sample states and cities first. This deletes and recreates the `hbnb_dev_db` database:

```bash
mysql -u root -p < web_flask/7-dump.sql
mysql -u root -p -e "ALTER DATABASE hbnb_dev_db CHARACTER SET latin1"
```

The second command makes new tables use the same character set as the sample data, which MySQL 8 requires. Then start a page from the project folder:

```bash
PYTHONPATH=. HBNB_TYPE_STORAGE=db HBNB_MYSQL_HOST=localhost \
HBNB_MYSQL_DB=hbnb_dev_db HBNB_MYSQL_USER=hbnb_dev \
HBNB_MYSQL_PWD=<password> python3 web_flask/8-cities_by_states.py
```

Open `http://localhost:5000/cities_by_states` in a browser.

[`web_flask/README.md`](web_flask/README.md) contains the original exercise descriptions.

## Deployment scripts

`0-setup_web_static.sh` prepares an Ubuntu server: it installs Nginx, creates the folders under `/data/web_static`, and serves the current release at `/hbnb_static/`.

The Fabric scripts then build on each other:

| Script | Tasks |
| --- | --- |
| `1-pack_web_static.py` | `do_pack` creates a dated `.tgz` archive of `web_static` in `versions/` |
| `2-do_deploy_web_static.py` | Adds `do_deploy`, which uploads an archive, unpacks it and points the `current` link at it |
| `3-deploy_web_static.py` | Adds `deploy`, which does both steps |

They use the Fabric 1.x API (`fabric.api`), available for Python 3 as the `Fabric3` package:

```bash
pip install Fabric3
fab -f 1-pack_web_static.py do_pack
```

Before deploying, replace the addresses in `env.hosts` with your own servers. The scripts connect as the `ubuntu` user:

```bash
fab -f 3-deploy_web_static.py deploy -i <path_to_ssh_key>
```

## Project structure

```text
AirBnB_clone_v2/
├── console.py                      # Command interpreter
├── models/                         # Data classes
│   ├── base_model.py
│   └── engine/
│       ├── db_storage.py           # MySQL storage
│       └── file_storage.py         # JSON file storage
├── setup_mysql_dev.sql             # Development database
├── setup_mysql_test.sql            # Test database
├── 0-setup_web_static.sh           # Nginx and folder setup
├── 1-pack_web_static.py            # Fabric: archive
├── 2-do_deploy_web_static.py       # Fabric: archive and upload
├── 3-deploy_web_static.py          # Fabric: full deployment
├── web_static/                     # Static HTML and CSS
├── web_flask/                      # Flask scripts, templates and styles
├── versions/                       # Archives created by do_pack
└── tests/                          # Unit tests
```

## Tests

The `tests/` folder follows the layout of the code and uses `unittest`. The style checks also need the `pep8` package. Some tests apply to only one of the two storage engines.

```bash
pip install pep8
python3 -m unittest discover tests
```

## Scope

This is a learning project. The instructions above cover the console with JSON storage, `create` and `all` with MySQL storage, and the Flask pages.

## Concepts practised

- Object-relational mapping with SQLAlchemy: tables, foreign keys, one-to-many and many-to-many relationships
- Interchangeable storage engines behind one set of methods
- Configuration through environment variables
- Flask routing, URL parameters and Jinja2 templates
- Server setup with Bash and Nginx
- Release folders and symbolic links for deployment with Fabric

## Authors and contributions

| Author | Main contributions to this repository |
| --- | --- |
| [Mutaganda Elysee](https://github.com/M-Elysee) | MySQL storage engine, `create` with attributes, storage selection, most of the `State` model, database setup scripts, server setup and Fabric deployment scripts, Flask scripts and templates |
| [Justin Majetich](https://github.com/justinmajetich) | Original project: much of the console and of the file storage engine, and the static website |
| Ezra Nobrega (`eNobreg`) | Original project: a large part of the console, and tests |
| Willington Mhlanga (`WillingtonM`) | `User`, `Place`, `City`, `Review` and `Amenity` models, and most of the tests |

The stylesheets in `web_flask/static/styles` are copies of those in `web_static`. The full list of authors is in [`AUTHORS`](AUTHORS).

## Original project README

The README of the original project is kept below as it was written. It describes the first stage, the console.

<details>
<summary>Show the original README</summary>

`````text
<center> <h1>HBNB - The Console</h1> </center>

This repository contains the initial stage of a student project to build a clone of the AirBnB website. This stage implements a backend interface, or console, to manage program data. Console commands allow the user to create, update, and destroy objects, as well as manage file storage. Using a system of JSON serialization/deserialization, storage is persistent between sessions.

---

<center><h3>Repository Contents by Project Task</h3> </center>

| Tasks | Files | Description |
| ----- | ----- | ------ |
| 0: Authors/README File | [AUTHORS](https://github.com/justinmajetich/AirBnB_clone/blob/dev/AUTHORS) | Project authors |
| 1: Pep8 | N/A | All code is pep8 compliant|
| 2: Unit Testing | [/tests](https://github.com/justinmajetich/AirBnB_clone/tree/dev/tests) | All class-defining modules are unittested |
| 3. Make BaseModel | [/models/base_model.py](https://github.com/justinmajetich/AirBnB_clone/blob/dev/models/base_model.py) | Defines a parent class to be inherited by all model classes|
| 4. Update BaseModel w/ kwargs | [/models/base_model.py](https://github.com/justinmajetich/AirBnB_clone/blob/dev/models/base_model.py) | Add functionality to recreate an instance of a class from a dictionary representation|
| 5. Create FileStorage class | [/models/engine/file_storage.py](https://github.com/justinmajetich/AirBnB_clone/blob/dev/models/engine/file_storage.py) [/models/_ _init_ _.py](https://github.com/justinmajetich/AirBnB_clone/blob/dev/models/__init__.py) [/models/base_model.py](https://github.com/justinmajetich/AirBnB_clone/blob/dev/models/base_model.py) | Defines a class to manage persistent file storage system|
| 6. Console 0.0.1 | [console.py](https://github.com/justinmajetich/AirBnB_clone/blob/dev/console.py) | Add basic functionality to console program, allowing it to quit, handle empty lines and ^D |
| 7. Console 0.1 | [console.py](https://github.com/justinmajetich/AirBnB_clone/blob/dev/console.py) | Update the console with methods allowing the user to create, destroy, show, and update stored data |
| 8. Create User class | [console.py](https://github.com/justinmajetich/AirBnB_clone/blob/dev/console.py) [/models/engine/file_storage.py](https://github.com/justinmajetich/AirBnB_clone/blob/dev/models/engine/file_storage.py) [/models/user.py](https://github.com/justinmajetich/AirBnB_clone/blob/dev/models/user.py) | Dynamically implements a user class |
| 9. More Classes | [/models/user.py](https://github.com/justinmajetich/AirBnB_clone/blob/dev/models/user.py) [/models/place.py](https://github.com/justinmajetich/AirBnB_clone/blob/dev/models/place.py) [/models/city.py](https://github.com/justinmajetich/AirBnB_clone/blob/dev/models/city.py) [/models/amenity.py](https://github.com/justinmajetich/AirBnB_clone/blob/dev/models/amenity.py) [/models/state.py](https://github.com/justinmajetich/AirBnB_clone/blob/dev/models/state.py) [/models/review.py](https://github.com/justinmajetich/AirBnB_clone/blob/dev/models/review.py) | Dynamically implements more classes |
| 10. Console 1.0 | [console.py](https://github.com/justinmajetich/AirBnB_clone/blob/dev/console.py) [/models/engine/file_storage.py](https://github.com/justinmajetich/AirBnB_clone/blob/dev/models/engine/file_storage.py) | Update the console and file storage system to work dynamically with all  classes update file storage |
<br>
<br>
<center> <h2>General Use</h2> </center>

1. First clone this repository.

3. Once the repository is cloned locate the "console.py" file and run it as follows:
```
/AirBnB_clone$ ./console.py
```
4. When this command is run the following prompt should appear:
```
(hbnb)
```
5. This prompt designates you are in the "HBnB" console. There are a variety of commands available within the console program.

##### Commands
    * create - Creates an instance based on given class

    * destroy - Destroys an object based on class and UUID

    * show - Shows an object based on class and UUID

    * all - Shows all objects the program has access to, or all objects of a given class

    * update - Updates existing attributes an object based on class name and UUID

    * quit - Exits the program (EOF will as well)


##### Alternative Syntax
Users are able to issue a number of console command using an alternative syntax:

	Usage: <class_name>.<command>([<id>[name_arg value_arg]|[kwargs]])
Advanced syntax is implemented for the following commands: 

    * all - Shows all objects the program has access to, or all objects of a given class

	* count - Return number of object instances by class

    * show - Shows an object based on class and UUID

	* destroy - Destroys an object based on class and UUID

    * update - Updates existing attributes an object based on class name and UUID

<br>
<br>
<center> <h2>Examples</h2> </center>
<h3>Primary Command Syntax</h3>

###### Example 0: Create an object
Usage: create <class_name>
```
(hbnb) create BaseModel
```
```
(hbnb) create BaseModel
3aa5babc-efb6-4041-bfe9-3cc9727588f8
(hbnb)                   
```
###### Example 1: Show an object
Usage: show <class_name> <_id>

```
(hbnb) show BaseModel 3aa5babc-efb6-4041-bfe9-3cc9727588f8
[BaseModel] (3aa5babc-efb6-4041-bfe9-3cc9727588f8) {'id': '3aa5babc-efb6-4041-bfe9-3cc9727588f8', 'created_at': datetime.datetime(2020, 2, 18, 14, 21, 12, 96959), 
'updated_at': datetime.datetime(2020, 2, 18, 14, 21, 12, 96971)}
(hbnb)  
```
###### Example 2: Destroy an object
Usage: destroy <class_name> <_id>
```
(hbnb) destroy BaseModel 3aa5babc-efb6-4041-bfe9-3cc9727588f8
(hbnb) show BaseModel 3aa5babc-efb6-4041-bfe9-3cc9727588f8
** no instance found **
(hbnb)   
```
###### Example 3: Update an object
Usage: update <class_name> <_id>
```
(hbnb) update BaseModel b405fc64-9724-498f-b405-e4071c3d857f first_name "person"
(hbnb) show BaseModel b405fc64-9724-498f-b405-e4071c3d857f
[BaseModel] (b405fc64-9724-498f-b405-e4071c3d857f) {'id': 'b405fc64-9724-498f-b405-e4071c3d857f', 'created_at': datetime.datetime(2020, 2, 18, 14, 33, 45, 729889), 
'updated_at': datetime.datetime(2020, 2, 18, 14, 33, 45, 729907), 'first_name': 'person'}
(hbnb)
```
<h3>Alternative Syntax</h3>

###### Example 0: Show all User objects
Usage: <class_name>.all()
```
(hbnb) User.all()
["[User] (99f45908-1d17-46d1-9dd2-b7571128115b) {'updated_at': datetime.datetime(2020, 2, 19, 21, 47, 34, 92071), 'id': '99f45908-1d17-46d1-9dd2-b7571128115b', 'created_at': datetime.datetime(2020, 2, 19, 21, 47, 34, 92056)}", "[User] (98bea5de-9cb0-4d78-8a9d-c4de03521c30) {'updated_at': datetime.datetime(2020, 2, 19, 21, 47, 29, 134362), 'id': '98bea5de-9cb0-4d78-8a9d-c4de03521c30', 'created_at': datetime.datetime(2020, 2, 19, 21, 47, 29, 134343)}"]
```

###### Example 1: Destroy a User
Usage: <class_name>.destroy(<_id>)
```
(hbnb) User.destroy("99f45908-1d17-46d1-9dd2-b7571128115b")
(hbnb)
(hbnb) User.all()
(hbnb) ["[User] (98bea5de-9cb0-4d78-8a9d-c4de03521c30) {'updated_at': datetime.datetime(2020, 2, 19, 21, 47, 29, 134362), 'id': '98bea5de-9cb0-4d78-8a9d-c4de03521c30', 'created_at': datetime.datetime(2020, 2, 19, 21, 47, 29, 134343)}"]
```
###### Example 2: Update User (by attribute)
Usage: <class_name>.update(<_id>, <attribute_name>, <attribute_value>)
```
(hbnb) User.update("98bea5de-9cb0-4d78-8a9d-c4de03521c30", name "Todd the Toad")
(hbnb)
(hbnb) User.all()
(hbnb) ["[User] (98bea5de-9cb0-4d78-8a9d-c4de03521c30) {'updated_at': datetime.datetime(2020, 2, 19, 21, 47, 29, 134362), 'id': '98bea5de-9cb0-4d78-8a9d-c4de03521c30', 'name': 'Todd the Toad', 'created_at': datetime.datetime(2020, 2, 19, 21, 47, 29, 134343)}"]
```
###### Example 3: Update User (by dictionary)
Usage: <class_name>.update(<_id>, <dictionary>)
```
(hbnb) User.update("98bea5de-9cb0-4d78-8a9d-c4de03521c30", {'name': 'Fred the Frog', 'age': 9})
(hbnb)
(hbnb) User.all()
(hbnb) ["[User] (98bea5de-9cb0-4d78-8a9d-c4de03521c30) {'updated_at': datetime.datetime(2020, 2, 19, 21, 47, 29, 134362), 'name': 'Fred the Frog', 'age': 9, 'id': '98bea5de-9cb0-4d78-8a9d-c4de03521c30', 'created_at': datetime.datetime(2020, 2, 19, 21, 47, 29, 134343)}"]
```
<br>
`````

</details>
