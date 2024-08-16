# CsvWriter.Write Method (IEnumerable(IEnumerable(Object)), Stream)
 

This method tries to write given values into given stream.

**Namespace:**&nbsp;<a href="a96e96fc-c59f-7a7e-307d-954b63f41876">Plexdata.CsvParser.Processors</a><br />**Assembly:**&nbsp;Plexdata.CsvParser.NET (in Plexdata.CsvParser.NET.dll) Version: 1.1.3+d5bef99aa35461ce4bafadf0bf2c2aeca18044ea

## Syntax

**C#**<br />
``` C#
public static void Write(
	IEnumerable<IEnumerable<Object>> content,
	Stream stream
)
```


#### Parameters
&nbsp;<dl><dt>content</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.collections.generic.ienumerable-1" target="_blank">System.Collections.Generic.IEnumerable</a>(<a href="https://docs.microsoft.com/dotnet/api/system.collections.generic.ienumerable-1" target="_blank">IEnumerable</a>(<a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">Object</a>))<br />The content array to be written to the CSV file.</dd><dt>stream</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.io.stream" target="_blank">System.IO.Stream</a><br />The stream to write given values into.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="https://docs.microsoft.com/dotnet/api/system.argumentexception" target="_blank">ArgumentException</a></td><td>This exception is thrown either in case of given values are invalid or if given stream does not allow write access.</td></tr><tr><td><a href="https://docs.microsoft.com/dotnet/api/system.argumentnullexception" target="_blank">ArgumentNullException</a></td><td>This exception is thrown if given stream is <null>.</td></tr></table>

## Remarks
This method performes writing of data with default settings. Using default settings means for example that special textual treatment is not applied.

## See Also


#### Reference
<a href="5ea497b2-b873-a39d-59b3-c0347d97c20e">CsvWriter Class</a><br /><a href="a6cc929e-31e2-00c1-312f-cee220f8bc58">Write Overload</a><br /><a href="a96e96fc-c59f-7a7e-307d-954b63f41876">Plexdata.CsvParser.Processors Namespace</a><br />