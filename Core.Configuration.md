# File based configuration
use: KocStack.Configuration.ConfigurationManager
SetConfigurationFileName - default is Kocstack.config

File syntax Like System.Configuration.ConfigurationManager, but uses hierarchy.
Better use helper functions - GetInt, GetDouble.... with default
 
Here you have: 
1.  app/web.config file
2.  hierarchy of kocstack(or custom).config files 
3.  environment variables ( default docker configuration). 
4.  `For mapped files / folders you can use __NEAREST_CONFIG_FILE parameter (or other specified in  nearest_config_file_key_name )` 


You can override hierarchy with lockItem attribute  lockItem="1" of your appSettings / connectionStrings
``` XML
 <connectionStrings>
    <add name="db" connectionString="data source=xxx;Initial Catalog=xxxx;Persist Security Info=True;User Id=000;Password=---;" providerName="System.Data.SqlClient" lockItem="1" />
```
## Simple encryption
any part of .config file may be ecrypted with:
{DECRYPT:_enrypted_base64_} 

password / decrypt method you can specify with SetConfigurationFileName 

# Database based configuration
use your implementation of KocStack.Configuration.GlobalConfigBase
- load data from the database, then in SetValues set your property

# Helper functions:
If it is better to use one parameter instead of several, it can be parsed using the function:

``` C#
var mm = KocStack.Core.Configuration.ConnectionStringParser("url=https://server.x.com/aaa/bbb;login=myUser");
mm.GetValue("url", "http://default.url.com/aa/bb");
``` 
