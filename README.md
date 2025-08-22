# Redis Persistence Explorer

This repository provides a Docker Compose setup to explore the behavior of Redis Cluster persistence, specifically focusing on the pros and cons of different persistence configurations: AOF-only, RDB-only, and both AOF and RDB enabled.

## Introduction

Redis offers two main persistence options:

*   **RDB (Redis Database):** The RDB persistence performs point-in-time snapshots of your dataset at specified intervals. It's a compact, single-file representation of your data.
*   **AOF (Append Only File):** The AOF persistence logs every write operation received by the server. These operations can then be replayed on server startup, reconstructing the original dataset.

This repository allows you to easily switch between these modes and observe their behavior in a Redis Cluster environment, especially in the context of disaster and recovery.

## Setup

1.  **Prerequisites:** You need to have Docker and Docker Compose installed on your system.
2.  **Clone the repository:** `git clone https://github.com/matrachma/redis-persistence.git`
3.  **Navigate to the directory:** `cd redis-persistence`

## How to Use

This repository is configured to use an environment variable `REDIS_CONF_DIR` to determine which Redis configuration to use. You can set this variable before running `docker-compose up`.

### 1. AOF-only Scenario

In this scenario, only AOF persistence is enabled. This provides the best data durability, as every write operation is logged to a file. However, the AOF file can grow large, and recovery can be slower than RDB.

To run this scenario:

```bash
export REDIS_CONF_DIR=aof-only
docker-compose up --build
```

### 2. RDB-only Scenario

In this scenario, only RDB persistence is enabled. This is a good option for backups and faster recovery. However, you may lose some data between snapshots.

To run this scenario:

```bash
export REDIS_CONF_DIR=rdb-only
docker-compose up --build
```

### 3. AOF and RDB Scenario

In this scenario, both AOF and RDB persistence are enabled. This gives you the durability of AOF and the backup/recovery benefits of RDB. When both are enabled, Redis will use the AOF file for recovery on startup.

To run this scenario:

```bash
export REDIS_CONF_DIR=aof-and-rdb
docker-compose up --build
```

## Exploring with the Python Client

Once the Docker Compose setup is running, the Python client will start automatically. You can interact with it in your terminal. The client provides a simple menu:

*   **1. Write current timestamp to 'last_write':** This will write the current timestamp to the Redis key `last_write`.
*   **2. Read the value of 'last_write':** This will read and display the current value of the `last_write` key.
*   **3. Exit:** This will exit the client.

### Disaster and Recovery Simulation

To simulate a disaster and recovery scenario, you can perform the following steps:

1.  **Write some data:** Use the Python client to write a timestamp to the `last_write` key.
2.  **Stop the cluster:** Press `Ctrl+C` in the terminal where `docker-compose` is running to stop the cluster.
3.  **Restart the cluster:** Run `docker-compose up` again (with the same `REDIS_CONF_DIR` environment variable set).
4.  **Check the data:** Use the Python client to read the value of the `last_write` key. You will observe different behaviors depending on the persistence mode you chose:

    *   **AOF-only:** The `last_write` key should still exist with the last value you wrote.
    *   **RDB-only:** The `last_write` key may or may not exist, depending on whether a snapshot was taken after you wrote the key. You might lose the last write.
    *   **AOF and RDB:** The `last_write` key should still exist, as Redis will use the AOF file for recovery.

## Pros and Cons

| Scenario      | Pros                                                                                                                                | Cons                                                                                                                                     |
|---------------|-------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------|
| **AOF-only**  | - Very durable, you won't lose any data (or at most 1 second of data).<br>- The AOF log is an append-only log, so it's safe from corruption. | - The AOF file can be much larger than the RDB file.<br>- AOF can be slower than RDB depending on the `fsync` policy.                      |
| **RDB-only**  | - RDB files are more compact than AOF files.<br>- RDB is faster on restart since it loads a single file.                               | - You can lose the last few minutes of data if Redis stops unexpectedly before a snapshot is saved.                                      |
| **AOF and RDB** | - Combines the durability of AOF with the backup benefits of RDB.<br>- You can have the best of both worlds.                          | - You need to manage two sets of persistence files.<br>- When both are enabled, Redis prioritizes the AOF for restart, which might be slower. |

## Cleaning Up

To stop and remove the containers, networks, and volumes created by Docker Compose, run:

```bash
docker-compose down -v
```
