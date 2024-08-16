# CsvExporter(*TInstance*).Save Method (IEnumerable(*TInstance*), String, CsvSettings, Boolean)
 

This method tries to save given values into given file.

**Namespace:**&nbsp;<a href="a96e96fc-c59f-7a7e-307d-954b63f41876">Plexdata.CsvParser.Processors</a><br />**Assembly:**&nbsp;Plexdata.CsvParser.NET (in Plexdata.CsvParser.NET.dll) Version: 1.1.3+d5bef99aa35461ce4bafadf0bf2c2aeca18044ea

## Syntax

**C#**<br />
``` C#
public static void Save(
	IEnumerable<TInstance> values,
	string filename,
	CsvSettings settings,
	bool overwrite
)
```


#### Parameters
&nbsp;<dl><dt>values</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.collections.generic.ienumerable-1" target="_blank">System.Collections.Generic.IEnumerable</a>(<a href="9d59976f-ae0e-32f4-31f4-b014969572b7">*TInstance*</a>)<br />The list of values to be written to the CSV file.</dd><dt>filename</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank">System.String</a><br />The fully qualified path of the output file.</dd><dt>settings</dt><dd>Type: <a href="8b4d0c00-b4f0-f233-b464-dc220635c16b">Plexdata.CsvParser.Processors.CsvSettings</a><br />The settings to be used to generate the output of the CSV file.</dd><dt>overwrite</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.boolean" target="_blank">System.Boolean</a><br />If true, then a possible existing file is overwritten. Otherwise, an exception is thrown if a file with the same name already exists.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="https://docs.microsoft.com/dotnet/api/system.argumentexception" target="_blank">ArgumentException</a></td><td>This exception is thrown either in case of given values are invalid or if given filename is invalid.</td></tr><tr><td><a href="https://docs.microsoft.com/dotnet/api/system.invalidoperationexception" target="_blank">InvalidOperationException</a></td><td>This exception is thrown if overwrite mode is disabled and given file already exists or in case of given file could not be deleted. Another reason could be the case when property parsing fails.</td></tr><tr><td><a href="https://docs.microsoft.com/dotnet/api/system.notsupportedexception" target="_blank">NotSupportedException</a></td><td>This exception is thrown in case of confirming and ordering the column offsets fails.</td></tr></table>

## Remarks
This method determines the file existence and performs file deletion if requested. Thereafter, the file content is handled by creating and processing a stream.

## See Also


#### Reference
<a href="9d59976f-ae0e-32f4-31f4-b014969572b7">CsvExporter(TInstance) Class</a><br /><a href="8e4febef-31ab-8e08-a4b9-071273f88b57">Save Overload</a><br /><a href="a96e96fc-c59f-7a7e-307d-954b63f41876">Plexdata.CsvParser.Processors Namespace</a><br />