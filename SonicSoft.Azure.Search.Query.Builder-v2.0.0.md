## Installation
```bash
dotnet add package SonicSoft.Azure.Search.Query.Builder --version 2.0.0
```
## Usage with dependency injection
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
- Dependency Injection
- Example
```c#
public static class QueryBuilderServiceCollection
    {
        public static IServiceCollection AddAppConfiguration(this IServiceCollection services,
            IConfiguration configuration)
        {
            services.AddSingleton<IAzureSearchProperties, AzureSearchProperties>();
            services.AddSingleton(new SearchConfiguration("yyyy-MM-dd", "|"));
            services.AddSingleton<IPropertyMapper, PropertyMapper>();

            services.AddSingleton<IDataFormat, DateTimeFormat>();
            services.AddSingleton<IDataFormat, NullDataFormat>();
            services.AddSingleton<IDataFormat, NumberFormat>();
            services.AddSingleton<IDataFormat, StringDataFormat>();
            services.AddSingleton<IQueryBuilder, StandardQueryBuilder>();
            services.AddSingleton<IQueryBuilder, CollectionQueryBuilder>();
            services.AddSingleton<ISearchQueryBuilder, SearchQueryBuilder>();

            return services;
        }
    }
```

## Usage without dependency injection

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
- Create **SearchQueryBuilder** object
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
- Finally Create you search builder
- Example
```c#
var _queryBuilder = new SearchQueryBuilder(queryBuilders);
```
## Sample code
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
  var roomsAndTagFilters = new List<SearchQueryParameter>
            {
                new SearchQueryParameter()
                {
                    Parent = AzureSearchProperties.Rooms,
                    Name = AzureSearchProperties.Rooms,
                    Value = "",
                    Type = DataType.String,
                    ODataOperator = ODataOperators.Any,
                    SubQueryParameterQueryCondition = QueryConditions.And,
                    SubQueryParameters = new List<SearchSubQueryParameter>
                    {
                        new SearchSubQueryParameter
                        {
                            AdditionalFilterParent = AzureSearchProperties.Rooms,
                            AdditionalFilterName = AzureSearchProperties.RoomType,
                            Value = "Standard Room",
                            Type = DataType.String,
                            ODataOperator = ODataOperators.Ne
                        },
                        new SearchSubQueryParameter
                        {
                            AdditionalFilterParent = AzureSearchProperties.Rooms,
                            AdditionalFilterName = AzureSearchProperties.RoomBaseRate,
                            Value = 100,
                            Type = DataType.Number,
                            ODataOperator = ODataOperators.Ge
                        },
                        new SearchSubQueryParameter
                        {
                            AdditionalFilterParent = AzureSearchProperties.Rooms,
                            AdditionalFilterName = AzureSearchProperties.Tags,
                            Value = "jacuzzi tub|bathroom shower",
                            Type = DataType.String,
                            ODataOperator = ODataOperators.SearchIn
                        }
                    }
                },
                new SearchQueryParameter()
                {
                    Parent = AzureSearchProperties.Tags,
                    Name = AzureSearchProperties.Tags,
                    Value = "view|laundry service",
                    Type = DataType.String,
                    ODataOperator = ODataOperators.SearchIn
                }
            };

 var countryQueryParameter = new SearchQueryParameters(new List<SearchQueryParameter>
            {
                new SearchQueryParameter
                {
                    Parent = AzureSearchProperties.Country,
                    Name = AzureSearchProperties.Country,
                    Value = "USA",
                    Type = DataType.String,
                    ODataOperator = ODataOperators.Eq
                }
            });

 var azureSearchQuery =
                searchQueryBuilder.BuildQuery(QueryConditions.Or, roomsAndTagQueryParameter, countryQueryParameter);
```
- Example 2 result
```bash
"((Rooms/any(x: x/Type ne 'Standard Room' and x/BaseRate ge 100 and search.in(x/Tags, 'jacuzzi tub|bathroom shower','|')) and search.in(Tags, 'view|laundry service', '|')) or Address/Country eq 'USA')"
```