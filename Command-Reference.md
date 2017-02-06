## Global Options
These options can be passed to any command.

#### --version, -v
Prints out the version of Ghost-CLI

#### --verbose, -V
Enables the verbose logging output (useful for debugging)

#### --development, -D
Instructs Ghost-CLI to run in development mode.

---

## `ghost install [version|local]`

Installs a version of Ghost. Command must be run inside an empty directory, or the directory to run in must be passed in via the `--dir` option.

### Arguments

#### version|local

Optionally specify a version of Ghost to install. If no version is specified, the latest available version will be installed.

Special Case: if you supply 'local' instead of a version number, it tells the CLI to install Ghost for local development, which is useful if you are developing themes on a local system. A local install will install in development mode, using sqlite as the database.

### Options

#### --dir, -d [directory]
Picks a directory to install Ghost in (directory does not have to exist). If this option is omitted, the current working directory will be used.

#### --no-setup, -N
Disable running of the `ghost setup` command after this command has finished.

#### --no-stack
This option is passed directly to the setup command, see [`ghost setup`](#--no-stack-1) for more details

#### Additional Options
There are several more advanced options that are passed to the `ghost config` sub-command, see [`ghost config`](#options-2) for more details

---

## `ghost setup`

Configures & sets up the ghost installation.

### Options

#### --no-stack
Disables the system stack check during setup. By default, if Ghost is not running in local development mode, it tries to enforce the default recommended system stack. See more information about the system stack [here](System Stack).

#### --local
This sets up ghost in local development mode. It is automatically passed in by `ghost install local` if you run that command, but if you run the install and setup steps separately for local development, make sure to pass in this option

#### Additional Options
There are several more advanced options that are passed to the `ghost config` sub-command, see [`ghost config`](#options-2) for more details

---

## `ghost config`
Create and manage configuration for a Ghost instance

### Arguments
`ghost config` accepts two optional arguments: `key` and `value`. Here are the three different combinations and what happens on each of them:

#### `ghost config` (no key or value specified)
If no key or value is specified, `ghost config` will create a new config file for the particular environment (development or production) that Ghost-CLI is running in. It will create this config by prompting for values or taking various [options](#options-2) and generating the config file based on that.

#### `ghost config [key]` (no value specified)
If a key is specified but no value is specified, the CLI will find and return the value in the config for the particular key you passed in. If no such value exists, nothing is output.

#### `ghost config [key] [value]`
If both key and value are specified, the CLI will set key = value in the config file.

### Options

#### --url
URL of the blog. Must include the protocol (e.g. http or https) and the fully qualified domain name

#### --pname
Process name of the blog. Defaults to the hostname of your blog (e.g. url = 'http://example.com', pname = 'example')

#### --port
Port that the Ghost instance should listen on. If not specified, it will default to the lowest available port >= 2368, unless you specify a port in your url (e.g. localhost:2369). If you specify a port in your URL and that port is not available, your url will be updated to reflect the port that is open.

#### --process
Process manager to run Ghost with. If you install ghost with `ghost install local`, the process manager default is 'local'. Otherwise, the default is `systemd`.

#### --db
Database engine to use. Possible values are `mysql` and `sqlite3`.

#### --dbpath
Path to database file (if using sqlite)

#### --dbhost
Database host (if using mysql)

#### --dbuser
Database username (if using mysql)

#### --dbpass
Database password (if using mysql)

#### --dbname
Database name (if using mysql)

---


