When creating views on top of the RamBase API, it can be useful to know some information about the resource you are using. To get this information we can use metadata requests. Read more about metadata requests at the [official RamBase API documentation](https://api.rambase.net/gettingstarted/metadata).

The SDK makes it easy to perform metadata requests. See the following code for an example on how to get metadata for the sales order list endpoint:

```C#
Metadata response = await api.GetMetadataAsync("sales/orders", ApiResourceVerb.GET);
```

The [Metadata class](https://github.com/RamBase/RamBaseApiDotNetSdk/blob/master/RamBaseApiSdk/Meta/Metadata.cs) contains parameters for Admittance, Fields, FilterFields, SortableFields and NamedFilters.

One use case for this is creating filter builders for list views. Or showing which columns are sortable in a table.