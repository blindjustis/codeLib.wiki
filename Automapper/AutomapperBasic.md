# Basic Automapper

It will map matching properties automatically.

Note in the example below, the property on Y is read only.
The mapping works because there is a constructor on `Y` with a parameter with a name (`value`) that matches the properties involved.

If the names don't match use `.ForCtorParam("name of parameter", opt => opt.MapFrom(src => src.Value))` on the `CreateMap()` result.

```csharp
    using AutoMapper;
    using System;

    public class X
    {
        public X( string value)
        {
            Value = value;
        }

        public string Value { get; private set; }
    }

    public class Y
    {
        public Y(string value)
        {
            Value = value;
        }

        public string Value { get; private set; }
    }


    class Program
    {
        static void Main(string[] args)
        {
            var config = new MapperConfiguration(cfg => {
                cfg.CreateMap<X, Y>();
            });

            var container = config.CreateMapper();

            var x = new X("Hello World");

            var y = container.Map<Y>(x);

            Console.WriteLine($"Y has value [{y.Value}]");
        }
    }
'''    

Note that in normal usage, the mappings need to be declared in both directions.

If you have the same property with different names in the two classes:

```csharp
    cfg.CreateMap<EstimateSeriesGenerator, EstimateSeriesEntity>()
        .ForMember(dest => dest.Frequency, opt => opt.MapFrom(src => src.GenerationFrequency));
    cfg.CreateMap<EstimateSeriesEntity, EstimateSeriesGenerator>()
        .ForMember(dest => dest.GenerationFrequency, opt => opt.MapFrom(src => src.Frequency));
```

If the properties differ in type you can set up a conversion. This example is useful for version (Timestamp) fields

```csharp
    cfg.CreateMap<string, byte[]>().ConvertUsing(s =>
    {
        if (string.IsNullOrWhiteSpace(s))
            return null;
        else
            return Convert.FromBase64String(s.Trim('"'));
    });

    cfg.CreateMap<byte[], string>().ConvertUsing(a =>
    {
        if (a == null || a.Length == 0)
            return null;

        return "\"" + Convert.ToBase64String(a) + "\"";
    });
```

Or for specific fields e.g. a JSON to NVarChar2

```csharp
    IJsonParser parser = new NsJsonParser(true);
    cfg.CreateMap<ZoneTree, HeadingOrderedTreeEntity>()
        .ForMember(det => det.OrderedTreeStorage, opt => opt.MapFrom(src => parser.GetString(src.Tree)));

    cfg.CreateMap<HeadingOrderedTreeEntity, ZoneTree>()
        .ForMember(det => det.Tree, opt => opt.MapFrom(src => parser.ReadString<TreeNode>(src.OrderedTreeStorage)));
```