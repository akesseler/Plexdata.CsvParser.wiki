# CsvImporter(*TInstance*) Methods
 


## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Private method](media/privmethod.gif "Private method")![Static member](media/static.gif "Static member")</td><td><a href="5e9910f6-bd28-9838-4d8a-1a01653ce574">Construct</a></td><td>
This method constructs an instance of type *TInstance* by calling its standard constructors.</td></tr><tr><td>![Private method](media/privmethod.gif "Private method")![Static member](media/static.gif "Static member")</td><td><a href="f95270dd-119e-c022-7a00-f73c2998e7eb">GetHeaderName</a></td><td>
This method returns the expected header name of a single column.</td></tr><tr><td>![Private method](media/privmethod.gif "Private method")![Static member](media/static.gif "Static member")</td><td><a href="bcfa2754-9a6e-fdc4-57f1-4e9a6d0441f1">IsHeaderLine</a></td><td>
This method tries to determine whether given list of cells contain all and only header names.</td></tr><tr><td>![Private method](media/privmethod.gif "Private method")![Static member](media/static.gif "Static member")</td><td><a href="6408745d-0440-bf52-0bef-4202210b9994">IsHeaderName</a></td><td>
The method evaluates whether give name equals to the header name set in the descriptor.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="023118a9-07ca-4723-b693-4fac058d2000">Load(Stream)</a></td><td>
This method tries to load all values from given stream.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="ca432992-923f-9787-6648-2425644e0089">Load(String)</a></td><td>
This method tries to load all values from given file.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="00a4a4de-697c-e67c-bcaf-039a142d864e">Load(Stream, CsvSettings)</a></td><td>
This method tries to load all values from given stream using given settings.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="5716adc5-fa43-5ee4-359d-775e454f2b7a">Load(String, CsvSettings)</a></td><td>
This method tries to load all values from given file using given settings.</td></tr><tr><td>![Private method](media/privmethod.gif "Private method")![Static member](media/static.gif "Static member")</td><td><a href="daecabcf-9b21-200d-ca8b-a4bfe38a28a1">ProcessLine</a></td><td>
This method tries to process given line according to given set of parameters.</td></tr><tr><td>![Private method](media/privmethod.gif "Private method")![Static member](media/static.gif "Static member")</td><td><a href="3edadec5-3bf2-cb47-623a-be284393dd8c">ValidateColumns</a></td><td>
This method validates the number of columns of each line.</td></tr><tr><td>![Private method](media/privmethod.gif "Private method")![Static member](media/static.gif "Static member")</td><td><a href="440c0eea-63cc-5a0c-a617-79518ebebf66">ValidateHeader</a></td><td>
This method tries to validate given headers by applying exact validation rules.</td></tr></table>&nbsp;
<a href="#csvimporter(*tinstance*)-methods">Back to Top</a>

## See Also


#### Reference
<a href="e7ffa9d9-0ef2-02e9-74eb-95b423660295">CsvImporter(TInstance) Class</a><br /><a href="a96e96fc-c59f-7a7e-307d-954b63f41876">Plexdata.CsvParser.Processors Namespace</a><br />