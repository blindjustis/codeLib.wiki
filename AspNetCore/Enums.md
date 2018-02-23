# Enums

So core provides an `Enum<T>Parse(string s)` but standard 2.0 does not(!)

Here is an implementation, with a bonus method that will convert an object either from the enum, the matching int or a string.

```csharp
    using System;

    public static class EnumUtils
    {
        public static T GetValue<T>(object o)
            where T : struct
        {

            switch (o)
            {
                case string s:
                    return Parse<T>(s);
                case T t:
                    return t;
                case int i:
                    return (T)(ValueType)i;
            }
            throw new ArgumentException();
        }

        public static T Parse<T>(string s)
            where T : struct
        {
            if (Enum.TryParse<T>(s, true, out T t)) return t;
            throw new ArgumentException();
        }
    }
    ```