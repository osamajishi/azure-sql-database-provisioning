# Provisioning an Azure SQL Database and Running Queries in Query Editor

## Objective

Create an Azure SQL logical server and database in East US, configure server firewall access, and create tables with T-SQL in the Azure Portal Query Editor.

## Resources Created

- Logical SQL server `databaseservertest13`, East US
- SQL database `Database`, Basic tier, 5 DTUs, 2 GB maximum size
- Client IP firewall rule for the connecting IPv4 address
- Firewall exception allowing Azure services and resources to access the server
- ARM template `template.json` at the repository root

## Implementation

### 1. Inspect the logical SQL server

Reviewed `databaseservertest13` in the Azure Portal to confirm it was available in East US with its server name and online database.

![SQL server overview](images/01-sql-server-overview.png)

### 2. Inspect the SQL database

Reviewed database `Database` to confirm it was online on the Basic pricing tier.

![SQL database overview](images/02-sql-database-overview.png)

### 3. Configure the server firewall

Enabled selected networks public access, added the client IPv4 firewall rule, and enabled the exception for Azure services and resources.

![Configure server firewall](images/03-configure-server-firewall.png)

### 4. Review the deployed resources

Reviewed the resource group to confirm the SQL database and logical SQL server in East US.

![Resource group resources](images/04-resource-group-resources.png)

## Validation

Signed in to Query Editor and executed T-SQL statements creating the `course` and `credit` tables. The messages pane confirmed the query executed successfully.

![Run Query Editor](images/05-run-query-editor.png)

## Key Learnings

- Azure SQL logical server and database provisioning
- Basic tier database sizing
- Server firewall rules and the Azure services exception
- Creating tables with T-SQL in Query Editor
