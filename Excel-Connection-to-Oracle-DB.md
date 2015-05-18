## Excel Connection to Oracle DB ##
Muriel set this up in order to hide connectivity detail to internal Oracle DB when Excel files are distribute outside Eurocontrol.

So this is in fact an indirect connection to our Oracle DB.

Launch you `ODBC Administrator` application

![Task bar search for ODBC Administrator](images/search_odbc_admin.png)


It should look something like this:

![ODBC Data Source Administrator without SAMAD20 connection](images/odbc_admin_pre.png)

Click on `Add...` in order to create a new connection:

![Create New Data Source with OracleClient12 driver selected](images/create_new_data_source_driver.png)

Now configure it as follows (in the `Application` tab):

<image of Oracle ODBC Driver Configuration for SAMAD20>
![Oracle ODBC Driver Configuration for SAMAD20 - Application tab](images/odbc_driver_config_application.png)

Leave all other Tabs with their default settings and press `OK`, they should look like the following snapshots:

![Oracle tab](images/odbc_driver_config_oracle.png)
![Workarounds tab](images/odbc_driver_config_workarounds.png)
![SQL Server Migration tab](images/odbc_driver_config_sql_server_migration.png)


You are done and should see the `SAMAD20` data source in the list

<image of ODBC Data Source Administrator with SAMAD20 connection>
![ODBC Data Source Administrator with SAMAD20 connection](images/odbc_admin_post.png)
