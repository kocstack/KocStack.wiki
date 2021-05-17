# File based configuration
use: KocStack.Configuration.ConfigurationManager
SetConfigurationFileName - default is Kocstack.config

File syntax Like System.Configuration.ConfigurationManager, but uses hierarchy.
Better use helper functions - GetInt, GetDouble.... with default
 
Here you have: 
1.  app/web.config file
2.  hierarchy of kocstack(or custom).config files
3.  environment variables ( default docker configuration)


You can override hierarchy with Important attribute  important="yes" 

` <connectionStrings>`
    `<add name="db" connectionString="data source=xxx;Initial Catalog=xxxx;Persist Security Info=True;User Id=000;Password=---;" providerName="System.Data.SqlClient" important="yes" />`

# Database based configuration
use your implementation of KocStack.Configuration.GlobalConfigBase
- load data from the database, then in SetValues set your property