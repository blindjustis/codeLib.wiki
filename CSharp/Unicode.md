# Unicode

BOM 

```csharp
    private static readonly byte[] utf8BOM = new byte[] { 0xEF, 0xBB, 0xBF };
    private static readonly byte[] utf16BEBOM = new byte[] { 0xFE, 0xFF };
    private static readonly byte[] utf16LEBOM = new byte[] { 0xFF, 0xFE };
    private static readonly byte[] utf32BEBOM = new byte[] { 0x00, 0x00, 0xFE, 0xFF };
    private static readonly byte[] utf32LEBOM = new byte[] { 0xFF, 0xFE, 0x00, 0x00 };
```

Encodings from BOM - refix is the byte buffer with the ist block of the file.

```csharp
    if (Enumerable.SequenceEqual(utf8BOM, prefix.Take(utf8BOM.Length))) return Encoding.UTF8;
    if (Enumerable.SequenceEqual(utf16BEBOM, prefix.Take(utf16BEBOM.Length))) return Encoding.BigEndianUnicode;
    if (Enumerable.SequenceEqual(utf16LEBOM, prefix.Take(utf16LEBOM.Length))) return Encoding.Unicode;
    if (Enumerable.SequenceEqual(utf32BEBOM, prefix.Take(utf32BEBOM.Length))) return new UTF32Encoding(bigEndian: true, byteOrderMark: false); ;
    if (Enumerable.SequenceEqual(utf32LEBOM, prefix.Take(utf32LEBOM.Length))) return Encoding.UTF32;
```


To determine the status of the end of a buffer when processing single characters - i.e. is the last character complete:

```csharp
totalbytes = 0;
var current = new char[1];
var baseStream = new MemoryStream(buffer);
var textStream = new StreamReader(baseStream, encoding);

//for all characters
var chin = textStream.Read(current, 0,1); 

if (chin == '\ud83d') //invalid character
{
    //should only happen at end of buffer where a character is split over segments
    //assumes full buffers till the last one - if not use the filled length in place of buffer.Length etc.
    var remainder = buffer.Length - totalbytes;
    //if remainder > 3 => error - not at end of buffer
    Buffer.BlockCopy(buffer, totalbytes, nextBuffer, 0, remainder); // => fill next buffer at offset remainder
}
else
{
    totalbytes += encoding.GetByteCount(current);
}
```