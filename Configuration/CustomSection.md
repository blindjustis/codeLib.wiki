# Custom Configuration section

## The Section

	using System.Configuration;
	public class IssuerConfigurationSection : ConfigurationSection
	{
	}
	
## Simple Properties
Are implemented as normal properties, with a `ConfigurationProperty` Attribute that use the base class for storage:
The first paramter is the attribute name in the configuration element

	[ConfigurationProperty("scheduleMins", DefaultValue = (long)1440, IsRequired = false)]
	[LongValidator(MinValue = 15, MaxValue = 60000, ExcludeRange = false)]
	public long ScheduleMins
	{
		get
		{
			return (long)this["scheduleMins"];
		}
		set
		{
			this["scheduleMins"] = value;
		}
	}

Note that they can have validator attributes and defaults.

## Collection Properties
They are decorated with a `ConfigurationCollection` attribute that indicates the type of the collection.
The other attributes indicate the element names for the standard collection operations.

	[ConfigurationProperty("issuers", IsDefaultCollection = false)]
	[ConfigurationCollection(typeof(IssuerConfigCollection),
		AddItemName = "add",
		ClearItemsName = "clear",
		RemoveItemName = "remove")]
	public IssuerConfigCollection IssuerConfigurations
	{
		get
		{
			var urlsCollection = (IssuerConfigCollection)base["issuers"];
			return urlsCollection;
		}
	}
	
This requires a collection class:

	public class IssuerConfigCollection : ConfigurationElementCollection
	{
	
	
		public override ConfigurationElementCollectionType CollectionType
		{
			get
			{
				return ConfigurationElementCollectionType.AddRemoveClearMap;
			}
		}
	
		protected override ConfigurationElement CreateNewElement()
		{
			return new IssuerConfiguration();
		}
	
		protected override object GetElementKey(ConfigurationElement element)
		{
			return ((IssuerConfiguration)element).Name;
		}
	
		public IssuerConfiguration this[int index]
		{
			get
			{
				return (IssuerConfiguration)BaseGet(index);
			}
			set
			{
				if (BaseGet(index) != null)
				{
					BaseRemoveAt(index);
				}
				BaseAdd(index, value);
			}
		}
	
		new public IssuerConfiguration this[string Name]
		{
			get
			{
				return (IssuerConfiguration)BaseGet(Name);
			}
		}
	
		public int IndexOf(IssuerConfiguration issuer)
		{
			return BaseIndexOf(issuer);
		}
	
		public void Add(IssuerConfiguration issuer)
		{
			BaseAdd(issuer);
		}
		protected override void BaseAdd(ConfigurationElement element)
		{
			BaseAdd(element, false);
		}
	
		public void Remove(IssuerConfiguration issuer)
		{
			if (BaseIndexOf(issuer) >= 0)
				BaseRemove(issuer.Name);
		}
	
		public void RemoveAt(int index)
		{
			BaseRemoveAt(index);
		}
	
		public void Remove(string name)
		{
			BaseRemove(name);
		}
	
		public void Clear()
		{
			BaseClear();
		}
	}
	
In this case it strongly types the content to a type called `IssuerConfiguration`

The items in the collection are of the type the collection supports:

	public class IssuerConfiguration : ConfigurationElement
	{
		[ConfigurationProperty("name", IsRequired = true, IsKey = true)]
		public string Name
		{
			get
			{
				return (string)this["name"];
			}
	
			set
			{
				this["name"] = value;
			}
		}
	
		[ConfigurationProperty("url", IsRequired = true)]
		public string Url
		{
			get
			{
				return (string)this["url"];
			}
			set
			{
				this["url"] = value;
			}
		}
	
		[ConfigurationProperty("certThumbprint", IsRequired = true)]
		public string CertThumbprint
		{
			get
			{
				return (string)this["certThumbprint"];
			}
			set
			{
				this["certThumbprint"] = value;
			}
		}
	
		[ConfigurationProperty("certLocation", IsRequired = true)]
		public string CertLocation
		{
			get
			{
				return (string)this["certLocation"];
			}
			set
			{
				this["certLocation"] = value;
			}
		}
	
		[ConfigurationProperty("certStoreName", IsRequired = true)]
		public string CertStoreName
		{
			get
			{
				return (string)this["certStoreName"];
			}
			set
			{
				this["certStoreName"] = value;
			}
		}	
	}
	
These are the attributes that will be present on the <add ... > element.

## Configuration file
The new section needs to be configured:

	<configSections>
		<section 
		name="issuersSection" 
		type="InsertCRLTestData.IssuerConfigurationSection, InsertCRLTestData" 
		allowLocation="true" 
		allowDefinition="Everywhere"
		/>
	
	</configSections>

The name is the container tag for the custom section. So for the example it may look like:

	<issuersSection>
		<issuers>
			<clear />
			<add name="CN=TESTCA, DC=CashfacSolutions, DC=com" 
					url="http://vmlivw08appb/CertEnroll/TESTCA.crl" 
					certThumbprint="4c a8 f3 2f 9b 2d 7a be d8 49 56 98 38 8f 3f fd 44 29 60 24"
					certLocation="LocalMachine"
					certStoreName="Root" />
		</issuers>
	</issuersSection>
	
## Access
The config in the custom section is accessed as follows:

	var issuerConfig = ConfigurationManager.GetSection("issuersSection") as IssuerConfigurationSection;
	
Note that the name is element wrapping the data.