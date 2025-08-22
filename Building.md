# Linux
## Requirements
- `cargo`
- `libsqlite3`
- `libssl`
- `libwayland`
- `qt` >= 5.15

## Building
Run `cargo build`

# Windows
## Requirements
- `cargo`
- `sqlite3.lib`

### Building SQLite3.lib
1. Download the SQLite source code and binary from [here](https://www.sqlite.org/download.html).
2. Extract the source code and binary to the same folder.
3. Open command prompt and run `lib /DEF:sqlite3.def /OUT:sqlite3.lib /MACHINE:x64`.
4. Save `sqlite3.lib` to a folder of your choice.
5. Create an environment variable called `SQLITE3_LIB_DIR` and set its value to the directory.

## Building
Run `cargo build`

# MacOS
## Requirements
- `cargo`
- `qt` >= 5.15

## Building
Run `cargo build`
