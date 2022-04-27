
KocStack supports working with serialization. You can Deserialize/Serialize JSON and XML objects. 

## JSON Serialization 

For JSON Serialization use methods from `DataContractJsonSerializer`
`
public static string Serialize(object data)
`
Method Serialize excepts object data -> it is your own object which you want to convert into string. KocStack uses `System.Runtime.Serialization.DataContractSerializer`  for serialization. 

For deserization use `public static TData Deserialize<TData>(string data)`, where you need to define TData. TData is class what you want to return as object with data from string data.

## XML Serialization

For XML Serialization use methods from `DataContractSerializer` or `XmlSerializer`. Which type of serialization you will use is up to you, but be careful both ways have different pros and cons. 
### DataContractSerializer
For XML Serialization use methods from `DataContractSerializer`
`
   public static string SerializeByType(object data)
` or      `public static string Serialize<TData>(TData data) `
For deserization use `public static TData Deserialize<TData>(string data)`, where you need to define TData. TData is class what you want to return as object with data from string data.

### XmlSerializer 

 For XML Serialization use methods from `XmlSerializer ` which using System.Xml.Serialization.XmlSerializer

For Serialization use `public static string Serialize<TData>(TData data) ` or  ` public static string SerializeObj(object data) `

For deserization use `public static TData Deserialize<TData>(string data)`, where you need to define TData. TData is class what you want to return as object with data from string data.
