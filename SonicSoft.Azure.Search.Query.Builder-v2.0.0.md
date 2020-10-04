## Installation
```bash
dotnet add package SonicSoft.Azure.Search.Query.Builder --version 2.0.0
```
## Usage 

#### Step 1
- Create your azure search index property list by inheriting **IAzureSearchProperties** interface
- Example
```c#
public class AzureSearchProperties : IAzureSearchProperties
{
	public const string HotelName = "HotelName";
	public const string StreetAddress = "StreetAddress";
	public const string Rooms = "Rooms";
	public const string RoomType = "Type";
	public const string RoomBaseRate = "BaseRate";

	public AzureSearchProperties()
	{
		SearchPropertyMaps = new List<SearchPropertyMap>()
		{
			CreateSearchPropertyMap(HotelName, HotelName, HotelName),
			CreateSearchPropertyMap(StreetAddress, StreetAddress, $"Address/{StreetAddress}"),
			CreateSearchPropertyMap(Rooms, Rooms, Rooms, true),
			CreateSearchPropertyMap(Rooms, RoomType, $"{RoomType}"),
			CreateSearchPropertyMap(Rooms, RoomBaseRate, $"{RoomBaseRate}"),
		};
	}

	public List<SearchPropertyMap> SearchPropertyMaps { get; set; }

	private SearchPropertyMap CreateSearchPropertyMap(string parent, string property, string azureSearchPropertyMap,
		bool isArray = false)
	{
		return new SearchPropertyMap
		{
			ParentPropertyName = parent,
			PropertyName = property,
			AzureSearchPropertyMap = azureSearchPropertyMap,
			IsArray = isArray
		};
	}
}
```
#### Step 2
- Create or dependency inject **SearchQueryBuilder** object
- Example
```c#
 var searchConfig = new SearchConfiguration("yyyy-MM-dd", "|");
```
#### Step 3
- Create or dependency inject **PropertyMapper** 
- Example
```c#
 var propertyMaps = new AzureSearchProperties();
 var mapper = new PropertyMapper(propertyMaps);
```
#### Step 4
- Create **DataFormat**
- Example
```c#
  var dataFormats = new List<IDataFormat>()
            {
                new DateTimeFormat(searchConfig),
                new NullDataFormat(),
                new NumberFormat(),
                new StringDataFormat()
            };
```
#### Step 5
- Create QueryBuilder list
- Example
```c#
 var queryBuilders = new List<IQueryBuilder>
            {
                new StandardQueryBuilder(filterMapper, searchConfig, dataFormats),
                new CollectionQueryBuilder(filterMapper, searchConfig, dataFormats)
            };
```
#### Step 6
- Finally Create or dependency inject you search builder
- Example
```c#
var _queryBuilder = new SearchQueryBuilder(queryBuilders);
```
#### Step 6
- Create your **SearchQueryParameters** and  Build your query using query builder
- Example 1
```c#
var searchOptions = new List<SearchQueryParameter>
	{
		new SearchQueryParameter()
		{
			Name = TestAzureSearchProperties.HotelName,
			Value = "Double Sanctuary Resort",
			Parent = TestAzureSearchProperties.HotelName,
			ODataOperator = ODataOperators.Eq
		}
	};
            
var actualQuery = _queryBuilder.BuildQuery(null, new SearchQueryParameters(searchOptions));
```
- Example 1 result
```bash
"HotelName eq 'Double Sanctuary Resort'"
```
- Example 2
```c#
 var searchOptions = new List<SearchQueryParameter>
 {
    new SearchQueryParameter()
    {
		Parent = TestAzureSearchProperties.Rooms,
		Name = TestAzureSearchProperties.Rooms,
		Value = "",
		ODataOperator = ODataOperators.Any,
		SubQueryParameterQueryOperators = QueryOperators.And,
		SubQueryParameters = new List<SearchSubQueryParameter>
		{
			new SearchSubQueryParameter
			{
				AdditionalFilterParent = TestAzureSearchProperties.Rooms,
				AdditionalFilterName = TestAzureSearchProperties.RoomType,
				Value = "Standard Room",
				ODataOperator = ODataOperators.Ne
			},
			new SearchSubQueryParameter
			{
				AdditionalFilterParent = TestAzureSearchProperties.Rooms,
				AdditionalFilterName = TestAzureSearchProperties.RoomBaseRate,
				Value = 100,
				ODataOperator = ODataOperators.Ge
			},
			new SearchSubQueryParameter
			{
				AdditionalFilterParent = TestAzureSearchProperties.Rooms,
				AdditionalFilterName = TestAzureSearchProperties.Tags,
				Value = "jacuzzi tub|bathroom shower",
				ODataOperator = ODataOperators.SearchIn
			}
		}
	},
	new SearchQueryParameter()
	{
		Parent = TestAzureSearchProperties.Tags,
		Name = TestAzureSearchProperties.Tags,
		Value = "view|laundry service",
		ODataOperator = ODataOperators.SearchIn
	}
};

var countryQuery = new SearchQueryParameters(new List<SearchQueryParameter>
{
	new SearchQueryParameter
	{
		Parent = TestAzureSearchProperties.Country,
		Name = TestAzureSearchProperties.Country,
		Value = "USA",
		ODataOperator = ODataOperators.Eq
	}
});

var actualQuery =
	_queryBuilder.BuildQuery(QueryOperators.Or, new SearchQueryParameters(searchOptions, QueryOperators.And), countryQuery);
```
- Example 2 result
```bash
"((Rooms/any(x: x/Type ne 'Standard Room' and x/BaseRate ge 100 and search.in(x/Tags, 'jacuzzi tub|bathroom shower','|')) and search.in(Tags, 'view|laundry service', '|')) or Address/Country eq 'USA')"
```