# TypeConverter.AsUInt8 Method 
 

This method converts given value into an object representing a Unsigned Byte type.

**Namespace:**&nbsp;<a href="b4d1cf18-c945-10e1-9b4d-a8f6ced52e15">Plexdata.CsvParser.Internals</a><br />**Assembly:**&nbsp;Plexdata.CsvParser.NET (in Plexdata.CsvParser.NET.dll) Version: 1.1.3+d5bef99aa35461ce4bafadf0bf2c2aeca18044ea

## Syntax

**C#**<br />
``` C#
private static Object AsUInt8(
	string value,
	bool exactly,
	bool nullable,
	CultureInfo culture,
	CsvMappings mapping
)
```


#### Parameters
&nbsp;<dl><dt>value</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank">System.String</a><br />The value to be converted.</dd><dt>exactly</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.boolean" target="_blank">System.Boolean</a><br />If true, a Format Exception is thrown in case of a conversion was impossible. Otherwise the Max Value is returned in such a case.</dd><dt>nullable</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.boolean" target="_blank">System.Boolean</a><br />Indicates whether given type is of type Nullable.</dd><dt>culture</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.globalization.cultureinfo" target="_blank">System.Globalization.CultureInfo</a><br />The culture information to be used for conversion.</dd><dt>mapping</dt><dd>Type: <a href="50a5a4f4-83af-f561-d065-898e6e31a7d8">Plexdata.CsvParser.Processors.CsvMappings</a><br />The mapping to be used for value transformation.</dd></dl>

#### Return Value
Type: <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">Object</a><br />An object representing the type-save version of converted value. A return value of Max Value may indicate a conversion error.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="https://docs.microsoft.com/dotnet/api/system.formatexception" target="_blank">FormatException</a></td><td>This exception is throw in case of a conversion has failed, but only if *exactly* is true.</td></tr></table>

## Remarks
A value of <null> is returned if given value is 'null' or 'empty' and its type is of type Nullable.

## See Also


#### Reference
<a href="3fcfdeb5-6039-10ff-d58e-97f1a6642a6e">TypeConverter Class</a><br /><a href="b4d1cf18-c945-10e1-9b4d-a8f6ced52e15">Plexdata.CsvParser.Internals Namespace</a><br />