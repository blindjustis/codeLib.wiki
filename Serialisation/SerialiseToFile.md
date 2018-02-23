# Serialise to File
Reference `System.Runtime.Serialization`

Classic c# serialisation can convert an object to either a binary or an XML representation.
Note that private members are also serialised.

	IFormatter formatter = new BinaryFormatter();
	using (var stream = new FileStream("MyFile.bin", FileMode.Create, FileAccess.Write, FileShare.None))
		formatter.Serialize(stream, objin);
		
This depends on the class being given the `[Serializable]` attribute

It can be read with:

	DoStuff objout;
	IFormatter formatter2 = new BinaryFormatter();
	using (var stream = new FileStream("MyFile.bin", FileMode.Open, FileAccess.Read, FileShare.Read))
		objout = (DoStuff)formatter2.Deserialize(stream);
		
properties can prevent serialisation with the `[NonSerialized]` attribute.		

It can be serialized to XML with `SoapFormatter` in place of `BinaryFormatter` and adding a reference to

`System.Runtime.Serialization.Formatters.Soap`
				
Note that properties that are lambdas can be serialised so long as the lambda is recreated in the app

e.g. Given the class

	[Serializable]
	public class DoStuff
	{
		public Action<string> OtherAction { get; set; }
	
		private string name = null;
	
		public DoStuff(string name)
		{
			this.name = name;
		}
	
		public void Action()
		{
			Console.WriteLine("Hello {0}", this.name);
		}
	}
		
The action can only be deserialised provided it has been recreated for another instance of the class (!)
I think it depends on the accidental recreation of the name of the lambda.
If the lambda in the deserialisation program has another lambda bound, that is the one that will execute.
In general this should be avoided(!)

	Action<string> otherAction = s => Console.WriteLine(s);
	//comment out this line and it fails unable to find the implementation of the "method"
	//note that the previous line of code is not sufficiant!
	var objin = new DoStuff("David") { OtherAction = otherAction };

