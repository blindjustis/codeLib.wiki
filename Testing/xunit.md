# Xunit testing

If you want to run xunit tests you need the following in your project

```xml
  <ItemGroup>
    <PackageReference Include="xunit" Version="2.3.1" />
    <PackageReference Include="xunit.runner.console" Version="2.3.1" />
    <PackageReference Include="xunit.runner.visualstudio" Version="2.3.1" />
    <DotNetCliToolReference Include="dotnet-xunit" Version="2.3.1" />
  </ItemGroup>
```

And make sure you have a `RuntimeFrameworkVersion` in the project file if you want to run from the command line:

```xml
  <PropertyGroup>
    <TargetFramework>netcoreapp2.0</TargetFramework>
    <RuntimeFrameworkVersion>2.0.3</RuntimeFrameworkVersion>
    <IsPackable>false</IsPackable>
  </PropertyGroup>
  ```

  Run tests as dotnet xunit with any usual flags like `--no-build`

  Test classes are POCOs with methods annotated with either `[Fact]` or `[Theory]`.
  Theory tests are data driven. 3 options:

 ##  Data in line (as it's an attribute it must be constants)

  ```csharp
   [Theory,
            InlineData("goodnight moon"),
            InlineData(" goodnight moon "),
            InlineData(" goodnight moon"),
            InlineData("goodnight moon "),
            InlineData("    goodnight moon  ")]
        private void TestStringTrim(string testString)
        {
            var testSource = CreateTestString(testString);
            var testSubject = new OFXClassProcessor(defaultEndClass, endList, false);
            var result = testSubject.GetTrimmedString(testSource.buffer, testSource.length);
            Assert.Equal(testSource.result, result);
        }
  ```

## In a method in the class with the tests

```csharp
    public class OFXClassProcessorTests
    {
        public static IEnumerable<object[]> SourceBuilder()
        {
            var source = BuildClass();
            return new []
            {
                new object[]{ source, BuildXmlInput(source, defaultEndClass, true), false},
                new object[]{ source, BuildCrLfInput(source, defaultEndClass, true), false},
                new object[]{ source, BuildXmlInput(source, defaultEndClass, false), true},
                new object[]{ source, BuildCrLfInput(source, defaultEndClass, false), true},
            };
        }

    [Theory,
            MemberData(nameof(SourceBuilder))]
        public void ProcessClass(Dictionary<string, string> source, string testData, bool endOnOpenFlag)
        {
            var testSubject = new OFXClassProcessor(defaultEndClass, "NOLIST", endOnOpenFlag);
            var res = ProcessStream(testData, strm => testSubject.ProcessClass(strm));

            Assert.False(res);  //ended class not list

            Assert.All(
                testSubject.Result,
                p => {
                    if( ! source.ContainsKey(p.Key))
                        throw new ArgumentException("Missing key", p.Key);

                    if (! (source[p.Key] == p.Value)) 
                        throw new ArgumentException("Value does not match", p.Value);
                    }
                );
        }
```

## Data in another class

```csharp
    public class OFXEncodingSnifferBOMTestData : OFXEncodingSnifferTestDataBase, IEnumerable<object[]>
    {
        private readonly List<object[]> _data = new List<object[]>
        {
            //byte[] input, string expectedEncoding
            new object[] { Encoding.UTF8.EncodingName, PrepareBuffer(utf8BOM, headers, Encoding.UTF8,"UNICODE","")},
            new object[] { Encoding.BigEndianUnicode.EncodingName, PrepareBuffer(utf16BEBOM, headers, Encoding.BigEndianUnicode, "UNICODE","")},
            new object[] { Encoding.Unicode.EncodingName, PrepareBuffer(utf16LEBOM, headers, Encoding.Unicode, "UNICODE","")},
            new object[] { utf32BE.EncodingName, PrepareBuffer(utf32BEBOM, headers, utf32BE, "UNICODE","")},
            new object[] { Encoding.UTF32.EncodingName, PrepareBuffer(utf32LEBOM, headers, Encoding.UTF32, "UNICODE","")},
        };

        public IEnumerator<object[]> GetEnumerator()
        {
            return _data.GetEnumerator();
        }

        IEnumerator IEnumerable.GetEnumerator()
        {
            return GetEnumerator();
        }
    }

    //in test class

        [Theory, ClassData(typeof(OFXEncodingSnifferBOMTestData))]
        public void TestBom(string expectedEncoding, byte[] input)
        {
            var testTarget = new OFXEncodingSniffer();
            var result = testTarget.ProbeForBOM(input, input.Length).Match(
                none => false,
                enc =>
                {
                    Assert.Equal(expectedEncoding, enc.EncodingName);
                    return true;
                });

            Assert.True(result, "encoding was not matched");
        }

```


From the command line the following filters are available:

```
 -trait "name=value"    : only run tests with matching name/value traits
                        : if specified more than once, acts as an OR operation
 -notrait "name=value"  : do not run tests with matching name/value traits
                        : if specified more than once, acts as an AND operation
 -method "name"         : run a given test method (should be fully specified;
                        : i.e., 'MyNamespace.MyClass.MyTestMethod')
                        : if specified more than once, acts as an OR operation
 -class "name"          : run all methods in a given test class (should be fully
                        : specified; i.e., 'MyNamespace.MyClass')
                        : if specified more than once, acts as an OR operation
 -namespace "name"      : run all methods in a given namespace (i.e.,
                        : 'MyNamespace.MySubNamespace')
```