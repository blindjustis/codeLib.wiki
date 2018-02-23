# Descriminated unions

example 1:

```csharp
using System;

namespace Juliet
{
    class Program
    {
        static void Main(string[] args)
        {
            Union3<int, char, string>[] unions = new Union3<int,char,string>[]
                {
                    new Union3<int, char, string>.Case1(5),
                    new Union3<int, char, string>.Case2('x'),
                    new Union3<int, char, string>.Case3("Juliet")
                };

            foreach (Union3<int, char, string> union in unions)
            {
                string value = union.Match(
                    num => num.ToString(),
                    character => new string(new char[] { character }),
                    word => word);
                Console.WriteLine("Matched union with value '{0}'", value);
            }

            Console.ReadLine();
        }
    }

    public abstract class Union3<A, B, C>
    {
        public abstract T Match<T>(Func<A, T> f, Func<B, T> g, Func<C, T> h);
        // private ctor ensures no external classes can inherit
        private Union3() { } 

        public sealed class Case1 : Union3<A, B, C>
        {
            public readonly A Item;
            public Case1(A item) : base() { this.Item = item; }
            public override T Match<T>(Func<A, T> f, Func<B, T> g, Func<C, T> h)
            {
                return f(Item);
            }
        }

        public sealed class Case2 : Union3<A, B, C>
        {
            public readonly B Item;
            public Case2(B item) { this.Item = item; }
            public override T Match<T>(Func<A, T> f, Func<B, T> g, Func<C, T> h)
            {
                return g(Item);
            }
        }

        public sealed class Case3 : Union3<A, B, C>
        {
            public readonly C Item;
            public Case3(C item) { this.Item = item; }
            public override T Match<T>(Func<A, T> f, Func<B, T> g, Func<C, T> h)
            {
                return h(Item);
            }
        }
    }
}
```

Option 2

```csharp
using System;
 
namespace Juliet
{
    class Program
    {
        static void Main(string[] args)
        {
            Union3<int, char, string>[] unions = new Union3<int,char,string>[]
                {
                    new Union3<int, char, string>(5),
                    new Union3<int, char, string>('x'),
                    new Union3<int, char, string>("Juliet")
                };
 
            foreach (Union3<int, char, string> union in unions)
            {
                string value = union.Match(
                    num => num.ToString(),
                    character => new string(new char[] { character }),
                    word => word);
                Console.WriteLine("Matched union with value '{0}'", value);
            }
 
            Console.ReadLine();
        }
    }
 
    public sealed class Union3<A, B, C>
    {
        readonly A Item1;
        readonly B Item2;
        readonly C Item3;
        int tag;
 
        public Union3(A item) { Item1 = item; tag = 0; }
        public Union3(B item) { Item2 = item; tag = 1; }
        public Union3(C item) { Item3 = item; tag = 2; }
 
        public T Match<T>(Func<A, T> f, Func<B, T> g, Func<C, T> h)
        {
            switch (tag)
            {
                case 0: return f(Item1);
                case 1: return g(Item2);
                case 2: return h(Item3);
                default: throw new Exception("Unrecognized tag value: " + tag);
            }
        }
    }
}
```