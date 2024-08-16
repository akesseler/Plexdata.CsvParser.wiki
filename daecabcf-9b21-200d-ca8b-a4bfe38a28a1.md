# CsvImporter(*TInstance*).ProcessLine Method 
 

This method tries to process given line according to given set of parameters.

**Namespace:**&nbsp;<a href="a96e96fc-c59f-7a7e-307d-954b63f41876">Plexdata.CsvParser.Processors</a><br />**Assembly:**&nbsp;Plexdata.CsvParser.NET (in Plexdata.CsvParser.NET.dll) Version: 1.1.3+d5bef99aa35461ce4bafadf0bf2c2aeca18044ea

## Syntax

**C#**<br />
``` C#
private static TInstance ProcessLine(
	string line,
	char separator,
	bool exactly,
	CultureInfo culture,
	CsvMappings mapping,
	List<ItemDescriptor> descriptors
)
```


#### Parameters
&nbsp;<dl><dt>line</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank">System.String</a><br />The line to be processed.</dd><dt>separator</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.char" target="_blank">System.Char</a><br />The separator to be used to split given line at.</dd><dt>exactly</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.boolean" target="_blank">System.Boolean</a><br />An exception of type 'FormatException' is throw if this parameter is 'true' and converting one of the values has failed. Otherwise, each variable is set to a default value. Which default value will be used in such a failure case depends on current data type. For example, strings using <null> as default value, 'false' is used as default for Boolean types, and the corresponding max-value is used for all other types.</dd><dt>culture</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.globalization.cultureinfo" target="_blank">System.Globalization.CultureInfo</a><br />The culture information to be used for data conversion.</dd><dt>mapping</dt><dd>Type: <a href="50a5a4f4-83af-f561-d065-898e6e31a7d8">Plexdata.CsvParser.Processors.CsvMappings</a><br />The value mappings to be used for an extended data interpretation.</dd><dt>descriptors</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.collections.generic.list-1" target="_blank">System.Collections.Generic.List</a>(<a href="1a67af30-3b66-c2f6-da9e-995136b9e348">ItemDescriptor</a>)<br />A list of data type descriptor items that help interpreting data.</dd></dl>

#### Return Value
Type: <a href="e7ffa9d9-0ef2-02e9-74eb-95b423660295">*TInstance*</a><br />An instance of class of type *TInstance*.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="https://docs.microsoft.com/dotnet/api/system.invalidoperationexception" target="_blank">InvalidOperationException</a></td><td>This exception is thrown for example if *TInstance* does not provide a default constructor.</td></tr><tr><td><a href="https://docs.microsoft.com/dotnet/api/system.formatexception" target="_blank">FormatException</a></td><td>This exception is thrown for example if 'exactly' is set to 'true' and one of the data items could not be converted.</td></tr><tr><td><a href="https://docs.microsoft.com/dotnet/api/system.notsupportedexception" target="_blank">NotSupportedException</a></td><td>This exception is thrown as soon as a class of type *TInstance* wants to use an unsupported data type.</td></tr></table>

## Remarks
This method processes given line by splitting it into its pieces and then by trying to convert each element into its type-safe object expression.

## See Also


#### Reference
<a href="e7ffa9d9-0ef2-02e9-74eb-95b423660295">CsvImporter(TInstance) Class</a><br /><a href="a96e96fc-c59f-7a7e-307d-954b63f41876">Plexdata.CsvParser.Processors Namespace</a><br />