# SQL – Day 1

**Started:** 28 October 2026
**Topic:** Setting up MySQL Server, MySQL Workbench and the Sakila sample database

> Complete everything below **before** the SQL class so you can run queries from the first session.

---

## Part 1: Install MySQL Server (Terminal)

### Step 1: Install Homebrew

Open Terminal and run:

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

Follow the on-screen steps (enter your Mac password when asked, and run any "Next steps" commands the installer prints). On an Intel Mac you can usually skip the extra PATH steps.

Check that it worked:

```bash
brew --version
```

### Step 2: Install MySQL

```bash
brew install mysql
```

### Step 3: Start the MySQL server

```bash
brew services start mysql
```

This also makes MySQL start automatically when you log in. If you'd rather run it manually, use this instead:

```bash
mysql.server start
```

### Step 4: Secure the installation (recommended)

```bash
mysql_secure_installation
```

This lets you **set a root password** and remove the default test settings. Choose the password you want for your server and remember it, because you will need it for Workbench.

### Step 5: Connect to MySQL

```bash
mysql -u root -p
```

Enter the root password you just set. If you get the `mysql>` prompt, the server is working. Type `exit` to leave.

---

## Part 2: Install MySQL Workbench

1. Download it from: https://dev.mysql.com/downloads/workbench/
2. Open the downloaded file and install it (on Mac, drag it into Applications).

---

## Part 3: Create a connection in Workbench

1. Open **MySQL Workbench**.
2. On the home screen, click the **+** next to "MySQL Connections".
3. Fill in:
   - **Connection Name:** anything, e.g. `Local MySQL`
   - **Hostname:** `127.0.0.1`
   - **Port:** `3306`
   - **Username:** `root`
4. Click **Store in Keychain** to save your root password, or leave it blank to be prompted each time.
5. Click **Test Connection**, then **OK**.
6. Double-click the new connection to open it.

---

## Part 4: Load the Sakila sample database

1. Download the Sakila database: https://downloads.mysql.com/docs/sakila-db.zip
2. Unzip the file.
3. In Workbench, open **sakila-schema.sql** (File > Open SQL Script).
4. Run these commands one by one:

```sql
DROP SCHEMA IF EXISTS sakila;
CREATE SCHEMA sakila;
USE sakila;
```

5. In the Workbench **Schemas** panel, click the refresh icon. `sakila` should now appear in your list of databases.

> **Optional:** the zip also contains `sakila-data.sql`. Open and run it the same way to fill the tables with data, otherwise the tables will be empty when you query them.

---

## Quick check

Run this in Workbench. If it returns rows, you are all set:

```sql
USE sakila;
SHOW TABLES;
```

## Checklist

- [ ] Homebrew installed (`brew --version` works)
- [ ] MySQL installed and running
- [ ] Root password set
- [ ] MySQL Workbench installed
- [ ] `Local MySQL` connection works
- [ ] Sakila database visible in Schemas
