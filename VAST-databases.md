In order to work on sequence data using VAST, a database containing reference definitions and sequence data is required. VAST databases are stored in directories with the following structure:
```bash
my_database\references.p
my_database\reads.p
my_database\Reports\
my_database\References\
my_database\Cassette Alignments\
```
The `.p` files are binaries containing the imported references and reads, as well as associated alignment and mapping data. The `Cassette Alignments` directory is populated when the cassettes are aligned using the [`vast align_cassettes`](https://github.com/verheytb/vast/wiki/Data-processing#aligning-silent-cassettes) command, and the `Reports` directory is where reports are output. The `References` directory is populated by exporting references using the [`vast export_references`](https://github.com/verheytb/vast/wiki/Viewing-and-exporting-data#exporting-references) command.

Before any other commands will work, a new database must be created, or an existing one loaded.

# Creating a new database

## Example
To create a new database:
```bash
vast new /dir/to/new/database
```
This will create a new directory that is automatically loaded as the working database.

## Usage
```
usage: vast new [-h] [-f] dbdir

positional arguments:
  dbdir        A database filename to store all generated and imported data.

optional arguments:
  -h, --help   show this help message and exit
  -f, --force  Force overwriting an existing database with a new one.
```

# Loading an existing database

## Example
To load an existing database, point to the database directory:
```bash
vast load /dir/to/new/database
```

## Usage
```
usage: vast load [-h] dbdir

positional arguments:
  dbdir

optional arguments:
  -h, --help  show this help message and exit
```