This document provides an overview of the functionality provided by the PostgresDB class for interacting with a PostgreSQL database in the Anomaly Generator system. The PostgresDB class includes the following methods:

## Main Methods
**__init__(self, host, port, username, password, database):** Initializes a PostgresDB object with the provided database connection parameters.

**connect(self):** Establishes a connection to the PostgreSQL database.

**disconnect(self):** Closes the connection to the PostgreSQL database.

**execute_query(self, query):** Executes a provided SQL query on the database.

**fetch_data(self, query):** Executes a provided SQL query and fetches the resulting data from the database.

**inject_anomaly(self, table_name, anomaly_definition):** Injects an anomaly into a specific table based on the provided anomaly definition.

**profile_database(self):** Retrieves and returns profiling information about the database, including schema, tables, and columns information.

**verify_anomaly(self, table_name, anomaly_definition):** Verifies if an anomaly has been correctly injected into a specified table.

## Transaction Methods
**begin_transaction(self):** Starts a new database transaction. Useful for bundling several queries into a single atomic operation.

**commit_transaction(self):** Commits the current transaction, making all changes made during the transaction permanent.

**rollback_transaction(self):** Rolls back the current transaction, undoing all changes made during the transaction.

## Utility Methods
**get_table_structure(self, table_name):** Retrieves and returns the structure (column names and types) of a specified table.

**list_tables(self):** Retrieves and returns a list of all tables in the database.

**get_database_size(self):** Retrieves and returns the size of the database. This could be useful for monitoring and managing database performance.

## Internal Methods
**_translate_query(self, query):** Translates a generic SQL query into a query compatible with the PostgreSQL dialect.
