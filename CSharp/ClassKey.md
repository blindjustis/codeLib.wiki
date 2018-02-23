# Using Classes as dictionary keys

Unless reference comparison is the requirement (possible)
a value based comparison can be created by adding an `IEquatable<T>`
interface implementation to the class. This is significantly more preformant than
using a struct which will use its default value comparison menthod.

This example also defines `IComparable` for sorting

```csharp
void Main()
{
	var a = new Dictionary<Key,int>{
		{ new Key{Year = 2017, Month = 3}, 66}
	};
	
	var result = a[new Key{Year = 2017, Month = 3}];
	result.Dump();
}

class Key : IEquatable<Key> , IComparable
{
	public int Year{get; set;}
	public int Month{get; set;}
	
	public override int GetHashCode() {
        return $"{Year}-{Month}".GetHashCode();
    }
    public override bool Equals(object obj) {
        return Equals(obj as Key);
    }
    public bool Equals(Key obj) {
        return obj != null && obj.Year == this.Year && obj.Month == this.Month;
    }

     public int CompareTo(object obj)
        {
            var other = obj as SummaryKey;

            if (this.Year < other.Year) return -1;
            else if (this.Year > other.Year) return 1;
            else if (this.Month < other.Month) return -1;
            else if (this.Month > other.Month) return 1;

            return 0;
        }
}
```