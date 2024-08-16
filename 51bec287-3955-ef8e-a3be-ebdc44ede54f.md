# CsvContainer.SetValue Method (Object, Int32, Int32)
 

Sets provided *value* at field referenced by *column* and *index*.

**Namespace:**&nbsp;<a href="a96e96fc-c59f-7a7e-307d-954b63f41876">Plexdata.CsvParser.Processors</a><br />**Assembly:**&nbsp;Plexdata.CsvParser.NET (in Plexdata.CsvParser.NET.dll) Version: 1.1.3+d5bef99aa35461ce4bafadf0bf2c2aeca18044ea

## Syntax

**C#**<br />
``` C#
public void SetValue(
	Object value,
	int column,
	int index
)
```


#### Parameters
&nbsp;<dl><dt>value</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">System.Object</a><br />The value to be set at provided column and index.</dd><dt>column</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.int32" target="_blank">System.Int32</a><br />The zero-based index of affected column.</dd><dt>index</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.int32" target="_blank">System.Int32</a><br />The zero-based index of affected row.</dd></dl>

## Remarks
First of all, provided value is converted into its string representation. As next this method tries to change current value in field referenced by provided column and index. The content remains unchanged if either the column or the index is out of range.

## See Also


#### Reference
<a href="cfc81dba-5c4a-2770-9cf7-5c44ffbf7121">CsvContainer Class</a><br /><a href="05b93a18-fb16-f1bd-629e-93dfc6770750">SetValue Overload</a><br /><a href="a96e96fc-c59f-7a7e-307d-954b63f41876">Plexdata.CsvParser.Processors Namespace</a><br /><a href="5e800e49-f24a-4dfb-4f05-4218aaf99643">CsvContainer.Culture</a><br /><a href="8439c90b-6d22-8361-c864-c6f1f12e3fc0">CsvContainer.Mappings</a><br /><a href="d20ab109-eda3-9750-7bf0-7cc2c60f20ef">CsvContainer.SetValue(TType)(TType, Int32, Int32)</a><br /><a href="2a2b1fef-a68d-2917-4063-198605861e9b">CsvContainer.TrySetValue(Object, Int32, Int32)</a><br /><a href="0adc4086-5833-22db-d7ff-258a2faf5517">TypeConverter.IntoString(Object, CultureInfo, CsvMappings)</a><br />