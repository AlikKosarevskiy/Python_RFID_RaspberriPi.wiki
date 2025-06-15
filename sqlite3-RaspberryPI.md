✅ 1. Check if SQLite3 is Installed

Open the terminal and run:

sqlite3 --version

If it shows a version like 3.34.1, you're good!
If not installed, install it with:

sudo apt update
sudo apt install sqlite3

✅ 2. Create and Open a Test Database

Let’s create a test SQLite database:

sqlite3 my_test.db

This opens an interactive SQLite shell.

Try these commands:

🛠️ SQL Code to Create Tables

Paste this into the sqlite3 rfid.db shell:

-- Table 1: Credits log
CREATE TABLE credits_log (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    fob_id INTEGER NOT NULL,
    datetime TEXT DEFAULT CURRENT_TIMESTAMP,
    function TEXT CHECK(function IN ('add', 'take')) NOT NULL,
    credits_rest INTEGER NOT NULL
    attraction INTEGER NOT NULL
);

-- Table 2: Fob usage
CREATE TABLE fob_usage (
    fob_id INTEGER PRIMARY KEY AUTOINCREMENT,
    fob_number TEXT NOT NULL,
);



`CREATE TABLE fobs_credits (`

    `fob_id INTEGER PRIMARY KEY AUTOINCREMENT,`

    `fob_number TEXT NOT NULL UNIQUE, -- например: '04A3C2F1'`

    `credits INTEGER NOT NULL`

`);`


Type .quit to exit.
🧪 Example Insertion (for testing)

You can try inserting data like this:

INSERT INTO credits_log (fob_id, function, credits) VALUES ('ABC123', 'add', 5);
INSERT INTO fob_usage (fob_id, attraction) VALUES ('ABC123', 1);


rfid@raspberrypi:~ $ sqlite3 --version
3.40.1 2022-12-28 14:03:47 df5c253c0b3dd24916e4ec7cf77d3db5294cc9fd45ae7b9c5e82ad8197f3alt1
rfid@raspberrypi:~ $ sqlite3 rfid.db
SQLite version 3.40.1 2022-12-28 14:03:47
Enter ".help" for usage hints.
sqlite> 
