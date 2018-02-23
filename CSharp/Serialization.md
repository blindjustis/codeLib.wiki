# Serialization

If you use data contracts - properties with private setters can be serialized:

```csharp
using  System.Runtime.Serialization.Json;
using  System.Runtime.Serialization;

[DataContract]
public class Message
{  
    public Message()  
    {
        ID = Guid.NewGuid();
        TimeCreated = DateTime.Now;
    }

    [DataMember]
    Guid ID { get; private set; }

    [DataMember]
    DateTime TimeCreated { get; private set; }
} 

public static class Helpers{

    public static string ToJsonString(this object obj)
    {
        var serializer = new DataContractJsonSerializer(obj.GetType());
        using (MemoryStream ms = new MemoryStream())
        {
            serializer.WriteObject(ms, obj);
            StringBuilder sb = new StringBuilder();
            sb.Append(Encoding.UTF8.GetString(ms.ToArray()));
            return sb.ToString();
        }
    }

    public static T ToObjectFromJson<T>(this string json)
    {
        var serializer = new DataContractJsonSerializer(typeof(T));

        using (MemoryStream ms = new MemoryStream(Encoding.UTF8.GetBytes(json)))
        {
            return (T) serializer.ReadObject(ms);
        }
    }
}

// so can do 
var obj = new Message();
var str = obj.ToJsonString();
var rez = str.ToObjectFromJson<Message>();
```