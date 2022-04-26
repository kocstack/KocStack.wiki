In **Kocstack.Core.Xml** is implemented some useful extension methods of `XmlElement, TextWriter, XmlTextReader`

## Loading XmlDocument

For loading XmlDocument use class `XmlDocument()` and LoadXml method.  
`XmlDocument xd = new XmlDocument();`
            `xd.LoadXml(xmlString);`

## Finding SubElements and atributes 

Then you can use a lot of extension methods e.g. `FindSubElement`, which returns `XmlElement `with name Body. 

`var body = xd.DocumentElement.FindSubElement("Body")`

Some extenesion methods allows you to work with element with specific namespace. 

If you need it is possible to find element by Path. Path is divided by ‘/’. 

`xd.DocumentElement.FindSubElementWithPath ("Element1/Element2/ReturnElement")`

If SubElement does not exist, method returns null. 

For getting only value of SubElement Use (if you expect different type, search methods ends with Integer, Long etc.)
`xd.DocumentElement.SubElementInnerText("Element1/Element2/ReturnElement");`

**Kocstack.Core.Xml** can work with atributes.
### Getting value of atribute 

`var Name = xd.DocumentElement.GetAttributeValue("name");`

It possible to returns atributes with specific types. Same as SubElements.

### Setting value of atribute 

`SetAttributeValue(this XmlElement el, string name, string value)`

## Remove and Update elements

In **Kocstack.Core.Xml** is possilbe to find some Remove methods. All of them starts with „Remove“. Same is for Update methods. 


