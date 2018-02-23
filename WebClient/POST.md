# POST data and read response

	public byte[] PostData(string url, byte[] data, string contentType, string accept)
	{
		HttpWebRequest request = (HttpWebRequest)WebRequest.Create(url);
		request.Method = "POST";
		request.ContentType = contentType;
		request.ContentLength = data.Length;
		request.Accept = accept;
		using (Stream stream = request.GetRequestStream())
			stream.Write(data, 0, data.Length);
	
		HttpWebResponse response = (HttpWebResponse)request.GetResponse();
		using (Stream respStream = response.GetResponseStream())
			return ToByteArray(respStream);
	}
	
	public byte[] ToByteArray(Stream stream)
	{
		byte[] buffer = new byte[BufferSize];
		using (MemoryStream ms = new MemoryStream())
		{
			int read = 0;
	
			while ((read = stream.Read(buffer, 0, buffer.Length)) > 0)
			{
				ms.Write(buffer, 0, read);
			}
	
			return ms.ToArray();
		}
	}