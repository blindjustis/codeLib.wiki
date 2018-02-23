# Caching 

If abstraction is required use 

	using System;
	
	/// <summary>
	/// the cache used by the various nonce caches
	/// to Insert - which fails if it already exists
	/// So only one remote call
	/// </summary>
	public interface ICacheImplementation
	{
		/// <summary>
		/// get/set the value for an index
		/// </summary>
		/// <param name="index">the index of the cached item</param>
		/// <returns>the cached value or null</returns>
		string this[string index] { get; set; }
	
		/// <summary>
		/// insert a value in the cache, this will fail if the
		/// </summary>
		/// <param name="key">the index to insert at</param>
		/// <param name="value">the value to insert</param>
		/// <param name="dt">absolute expiry</param>
		void Insert(string key, string value, DateTime dt);
	
		/// <summary>
		/// remove an item form the cache
		/// </summary>
		/// <param name="index">the index of the item to remove</param>
		void Remove(string index);
	}
	
And then in memory

	using System;
	using System.Web;
	using System.Web.Caching;
	
	/// <summary>
	/// implementation of cache using http cache
	/// </summary>
	public class LocalCache : Cashfac.Sso.ICacheImplementation
	{
		/// <summary>
		/// the local cache
		/// </summary>
		private Cache cache = null;
	
		/// <summary>
		/// Initialises a new instance of the <see cref="LocalCache" /> class
		/// </summary>
		public LocalCache()
		{
			this.cache = HttpRuntime.Cache;
		}
	
		/// <summary>
		/// delegate method
		/// </summary>
		/// <param name="index">the lookup key</param>
		/// <returns>the cache entry</returns>
		public string this[string index]
		{
			get
			{
				return this.cache[index] as string;
			}
	
			set
			{
				this.cache[index] = value;
			}
		}
	
		/// <summary>
		/// selected delegation to the required parameters
		/// The Cache storage rules
		/// </summary>
		/// <param name="key">the key to insert</param>
		/// <param name="value">the value to insert</param>
		/// <param name="dt">the absolute expiry of the pair</param>
		public void Insert(string key, string value, DateTime dt)
		{
			if (this[key] == null)
			{
				this.cache.Insert(key, value, null, dt.ToLocalTime(), Cache.NoAbsoluteExpiration);
			}
			else
			{
				throw new ArgumentException("Already Cached", "newValue");
			}
		}
	
		/// <summary>
		/// again simple delegation
		/// </summary>
		/// <param name="index">the index of the item to remove</param>
		public void Remove(string index)
		{
			this.cache.Remove(index);
		}
	}
	
 