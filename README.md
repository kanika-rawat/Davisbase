# Davisbase

A database engine written in Java, described by the author as similar to a hybrid between MySQL and SQLite. This is an older project from 2019, preserved here as it was written.

## Repository structure

```text
DB DavisBase/
  ReadMe.txt          Original notes and supported commands
  src/
    DavisBase.java    The database engine source code (single Java file)
  bin/                Compiled class files
  data-repository/    Data files used by the engine
```

## Exploring the code

Start with `DB DavisBase/src/DavisBase.java` for the implementation, and `DB DavisBase/ReadMe.txt` for the original notes that came with the project.

## Supported commands

According to `ReadMe.txt`, the engine supports:

- `CREATE TABLE` and `DROP TABLE`
- `INSERT INTO TABLE ... VALUES ...`
- `SELECT ... FROM ... WHERE ...`
- `UPDATE ... SET ... WHERE ...`
- `DELETE FROM TABLE ... WHERE ...`
- `CREATE INDEX ON ...`
- `SHOW TABLES;`
- `HELP;`
- `VERSION;`
- `EXIT;`

Supported data types listed there are `INT`, `LONG`, `SHORT`, `FLOAT`, `DOUBLE`, `YEAR`, `TIME`, `DATETIME`, `DATE`, and `TEXT`.

## Running it

The original `ReadMe.txt` says to run the program from the command line as:

```text
java DavisBase
```

That instruction is reproduced from the project's own notes and has not been re-verified against a current Java version.
