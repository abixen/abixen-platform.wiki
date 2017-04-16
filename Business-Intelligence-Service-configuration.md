## Data Source types

Business Intelligence supports two types of Data Sources:
* Database
* File (Excel, CSV)

Depends on which one you want to use, go to a right section of this tutorial.
A configuration of Business Intelligence Service you can find in Data Sources tab of the Control Panel.

## Database connection

In order to create a database data source, you must prepare a database connection. Open tab **Database connections**. You will be able to see a list of existing connections:

![Abixe Platform Business Intelligence Reporting Charts Example 1](https://github.com/abixen/abixen-platform/raw/master/documentation-image/user-manual/business-intelligence/control-panel/abixen-platform-business-intelligence-connections.png)

In order to add a new one, click **New Database Connection** button. You have to see a creation form. Business Intelligence Service supports connection to following databases:

* H2 - embedded in the application
* Oracle
* PostgresSQL
* MySQL
* MSSQL

We are going to integrate with more databases, as well as NoSQL databases.

![Abixe Platform Business Intelligence Reporting Charts Example 1](https://github.com/abixen/abixen-platform/raw/master/documentation-image/user-manual/business-intelligence/control-panel/abixen-platform-business-intelligence-connection-add.png)

## Database Data Source

Having a created database connection, you can begin to create a database data source. Go to **Database Data Sources** tab. You will see a list of existing data sources:

![Abixe Platform Business Intelligence Reporting Charts Example 1](https://github.com/abixen/abixen-platform/raw/master/documentation-image/user-manual/business-intelligence/control-panel/abixen-platform-business-intelligence-data-sources.png)

In order to create a new one, click **New Database Data Source** button. You have to see a new form of data source creation. There are some fields, you have to fill out:

* **Name** - a name of your data source. The name will be displaying on some lists of available datasources
* **Description** - an optional field - a short description of your data source. The description will be displaying on some lists of available datasources
* **Database connection** - here you can select one of your connections to database you have created in the previous step. The data source will be pulling data from this database.
* **Table/view from selected connection** - the application will automatically pull available tables and views within a database defined by the connection. Select the only one you want to use to expose data from your datasource.
* **Table of columns**

![Abixe Platform Business Intelligence Reporting Charts Example 1](https://github.com/abixen/abixen-platform/raw/master/documentation-image/user-manual/business-intelligence/control-panel/abixen-platform-business-intelligence-data-source-add.png)


![Abixe Platform Business Intelligence Reporting Charts Example 1](https://github.com/abixen/abixen-platform/raw/master/documentation-image/user-manual/business-intelligence/control-panel/abixen-platform-business-intelligence-data-source-filter.png)

![Abixe Platform Business Intelligence Reporting Charts Example 1](https://github.com/abixen/abixen-platform/raw/master/documentation-image/user-manual/business-intelligence/control-panel/abixen-platform-business-intelligence-file-data-list.png)

![Abixe Platform Business Intelligence Reporting Charts Example 1](https://github.com/abixen/abixen-platform/raw/master/documentation-image/user-manual/business-intelligence/control-panel/abixen-platform-business-intelligence-file-data-add.png)

![Abixe Platform Business Intelligence Reporting Charts Example 1](https://github.com/abixen/abixen-platform/raw/master/documentation-image/user-manual/business-intelligence/control-panel/abixen-platform-business-intelligence-file-data-sources.png)

![Abixe Platform Business Intelligence Reporting Charts Example 1](https://github.com/abixen/abixen-platform/raw/master/documentation-image/user-manual/business-intelligence/control-panel/abixen-platform-business-intelligence-file-data-source-add.png)