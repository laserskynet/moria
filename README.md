# MORIA

**MO**ngodb **R**epository for **I**nformation and **A**rchiving

MORIA is a Python framework built on MongoDB for archiving and retrieving experimental data from high-repetition-rate (HRR) high-energy-density (HED) experiments. It provides a structured, diagnostic-first data model designed to scale with experiment complexity and data volume.

---

## Resources

| | |
| :--- | :--- |
| [User Manual](docs/MORIA_User_Manual__version_1_0_1.pdf) | Full documentation including API reference and field tables |
| [API](database/) | Python source for the Connection, Admin, Storage, and Query modules |
| [Examples](examples/) | Annotated scripts covering the full archival and query workflow |
| [Database Utilities](database_utils/) | Shell scripts for database creation, backup, and restore |

---

## Key Features

- **Diagnostic-first** — data is queryable by diagnostic type, retrieving all related raw and processed data from a shot without referencing individual hardware
- **GridFS integration** — images and large files (>16 MB) are stored via MongoDB GridFS with metadata co-located in the same database
- **Horizontal scaling** — capacity grows by adding nodes with no schema changes
- **Dynamic schema** — instruments and diagnostics can be added at any time without disrupting existing pipelines
- **Tiered access** — read-only, read/write, and admin credential tiers via environment variables

---

## Requirements

- **MongoDB** 8.0+ — [Installation Guide](https://www.mongodb.com/docs/manual/installation/)
- **Python** 3.8+ with packages: `pymongo`, `numpy`, `pillow`, `python-dateutil`

---

## Setup

### 1. Install MongoDB and start the service

Follow the [MongoDB installation guide](https://www.mongodb.com/docs/manual/installation/) for your Linux distribution, then start the service:

```bash
sudo service mongod start
```

For production deployments, MongoDB recommends running a [replica set](https://www.mongodb.com/docs/manual/replication/) rather than a standalone instance to provide redundancy and support horizontal scaling.

### 2. (Optional) Configure authentication

MongoDB supports several [authentication mechanisms](https://www.mongodb.com/docs/manual/core/authentication/). MORIA uses SCRAM credential pairs passed via environment variables — set them for each role you need. Both variables in a pair must be set together or not at all; if unset MORIA connects without authentication.

| Role | Variables |
| :--- | :--- |
| Admin | `MONGO_ADMIN_USER`, `MONGO_ADMIN_PASS` |
| Read/Write | `MONGO_RW_USER`, `MONGO_RW_PASS` |
| Read-only | `MONGO_READONLY_USER`, `MONGO_READONLY_PASS` |

See the [MongoDB role-based access control docs](https://www.mongodb.com/docs/manual/core/authorization/) for guidance on creating users with the appropriate built-in roles.

### 3. Create the database

```bash
./database_utils/create_database <database_name>
```

This creates all required collections and indexes. See [database_utils/README.md](database_utils/README.md) for backup and restore commands.

### 4. Initialize instruments and diagnostics

Register your hardware with the Administration API before archiving any data. See [examples/](examples/) for a complete walkthrough.

---

## Database Structure

Seven collections are organized into two groups:

| Group | Collection | Contents |
| :--- | :--- | :--- |
| Data | `acquisitions` | Scalar and array measurements |
| Data | `processed_data` | Post-processed and derived results |
| Data | `fs.files` / `fs.chunks` | GridFS image and large file storage |
| Admin | `instruments` | Registered instrument types |
| Admin | `diagnostics` | Registered diagnostic labels |
| Admin | `run_setup` | Global parameters (shot counter, experiment name) |

Each document contains a `data` sub-dictionary and a `metadata` sub-dictionary. Required metadata fields vary by collection — see the [User Manual](docs/MORIA_User_Manual__version_1_0_1.pdf) for the full field reference.
