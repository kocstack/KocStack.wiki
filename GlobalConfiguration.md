## Global Configuration
Global Configuration is a set of key – values which are stored in database. With these values you can control whole your program and change behavior real-time. In code you can set default values, which is good advantage, than it is not necessary to set values in DB before publishing on the server and your application will work correctly with default values.

### Init

You need to create new class and derive from ` GlobalConfigBase`.  
`
public class GlobalConfig: GlobalConfigBase
`
In this class create your properties with specific types what you need. 

Examples:

`
public int MaxSizeBytes;
`

`
public bool UseNewVersionOfApp;
`

`
public string WelcomeMessage;
`

Then you have to override method SetValues() 

`
public override void SetValues()
`
In this method you need to map it and set default value. It means that it will work without DB and program will not crash on NullPointerException. 
It uses method starts with Get + Type -> e.g. `GetInt, GetBool, GetString` … it except two arguments -> Name of value stored in DB and default value. This default value is used only when the key is not found in DB. 

`
MaxSizeBytes = GetInt("MaxSizeBytes ", 42);`


`UseNewVersionOfApp = GetBool("UseNewVersionOfApp", false);`

`WelcomeMessage = GetString("WelcomeMessage ", "Welcome to our new page");
`
### Getting object of GlobalConfig

Last thing what you need is getter for instance of your class. 

`
  public static GlobalConfig GetConfig()
        {
            Return KocStack.Configuration.GlobalConfigExt<GlobalConfig>.GetConfig();
        }
`


### Using of GlobalConfiguration

Using of these GlobalConfiguration parameters in code is quite simple. Just call previous function and store returned value to variable. For example 
`
var cfg = GC.Configuration.GlobalConfig.GetConfig();
`
And then you have all propreties in your object cfg. 


`
cfg.UseNewVersionOfApp
cfg.MaxSizeBytes
cfg.WelcomeMessage
`


### Edit of DB values 

When you insert into your DB – Table Name: `global_config`, then in few moments it will change it in your program. 

Example (Oracle DB): 

`
INSERT INTO myDB.global_config (ATTR_KEY,ATTR_VALUE,ATTR_NAME) VALUES ('MaxSizeBytes', '2048' , 'MaxSizeBytes');
`

If you need to control only some servers you need to insert special Keys -> It starts with name of server and then divided with |
Example:

`
INSERT INTO iszrconfig.global_config (ATTR_KEY,ATTR_VALUE,ATTR_NAME) VALUES (serverName123|MaxSizeBytes', '1' , 'serverName123|MaxSizeBytes');
`

These global parameters will be use only on server with name serverName123
