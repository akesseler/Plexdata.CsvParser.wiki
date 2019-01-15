# ProcessHelper.ConvertToString Method (Object, CultureInfo, CsvMappings, Boolean)
 

This method tries to convert an object into its string representation.

**Namespace:**&nbsp;<a href="f6e615af-57ef-775b-d918-7fc98d40df8f">Plexdata.CsvParser.Helpers</a><br />**Assembly:**&nbsp;Plexdata.CsvParser.NET (in Plexdata.CsvParser.NET.dll) Version: 1.0.2.0 (1.0.2)

## Syntax

**C#**<br />
``` C#
public static string ConvertToString(
	Object value,
	CultureInfo culture,
	CsvMappings mapping,
	out bool quoting
)
```


#### Parameters
&nbsp;<dl><dt>value</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />The object to get its string representation for.</dd><dt>culture</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/kx54z3k7" target="_blank">System.Globalization.CultureInfo</a><br />The culture to be used for data conversion.</dd><dt>mapping</dt><dd>Type: <a href="50a5a4f4-83af-f561-d065-898e6e31a7d8">Plexdata.CsvParser.Processors.CsvMappings</a><br />The mapping to be used for value transformation.</dd><dt>quoting</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />The out parameter that describes if an object value should be surrounded by double-quotes.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a><br />The string representation of given object.

## Remarks
The *quoting* out parameter is only true if given value is of type string. Otherwise, this parameter is false.

## See Also


#### Reference
<a href="4f792a5a-b9c6-9564-1e88-a600d9495053">ProcessHelper Class</a><br /><a href="1f093c31-607f-6b99-3255-feedbf4294de">ConvertToString Overload</a><br /><a href="f6e615af-57ef-775b-d918-7fc98d40df8f">Plexdata.CsvParser.Helpers Namespace</a><br /><a href="b137fc51-5d20-41bb-2c5c-1c5934c74c6a">ProcessHelper.ConvertToString(Object, CultureInfo, CsvMappings)</a><br />