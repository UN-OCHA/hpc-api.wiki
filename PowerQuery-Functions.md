This page documents a number of PowerQuery functions that perform common data processing tasks for HPC data, and can be used in PowerBI or Excel.

## `GetLocationsById`

This function takes a Service URL (e.g. `https://api.hpc.tools`) and list of location IDs, and produces a detailed table with all locations in HPC up to admin level3 (including deactivated locations), including the admin0, admin1, admin2 and admin3 IDs, names and Pcodes for all of a location's parents, and a `name`, `id` and `pcode`.

This is useful for example to lookup locations that are used in disaggregated caseloads or indicators throughout HPC.

```pqm
(Service as text, locationIDs as list) => let
    Data = List.Transform(locationIDs, (locationId) => Json.Document(Web.Contents(Service & "/v2/public/location/" & Number.ToText(locationId) & "?maxLevel=3&status=all"))[data]),
    Countries = Table.FromList(Data, Splitter.SplitByNothing(), {"Admin0"}),
    AddAdmin0Id = Table.AddColumn(Countries, "Admin0Id", each [Admin0][id]),
    AddAdmin0Name = Table.AddColumn(AddAdmin0Id, "Admin0Name", each [Admin0][name]),
    AddAdmin0PCode = Table.Buffer(Table.AddColumn(AddAdmin0Name, "Admin0Pcode", each [Admin0][pcode])),

    AddAdmin0FinalId = Table.AddColumn(AddAdmin0PCode, "id", each [Admin0][id]),
    AddAdmin0FinalName = Table.AddColumn(AddAdmin0FinalId, "name", each [Admin0][name]),
    AddAdmin0FinalPCode = Table.AddColumn(AddAdmin0FinalName, "pcode", each [Admin0][pcode]),
    AddAdmin0FinalAdminLevel = Table.AddColumn(AddAdmin0FinalPCode, "AdminLevel", each 0),

    // Admin 1
    AddAdmin0Children = Table.AddColumn(AddAdmin0Name, "Admin1", each [Admin0][children]),
    ExpandAdmin1 = Table.SelectRows(Table.ExpandListColumn(AddAdmin0Children, "Admin1"), each [Admin1] <> null),
    AddAdmin1Id = Table.AddColumn(ExpandAdmin1, "Admin1Id", each [Admin1][id]),
    AddAdmin1Name = Table.AddColumn(AddAdmin1Id, "Admin1Name", each [Admin1][name]),
    AddAdmin1PCode = Table.Buffer(Table.AddColumn(AddAdmin1Name, "Admin1Pcode", each [Admin1][pcode])),

    AddAdmin1FinalId = Table.AddColumn(AddAdmin1PCode, "id", each [Admin1][id]),
    AddAdmin1FinalName = Table.AddColumn(AddAdmin1FinalId, "name", each [Admin0][name] & " -> " & [Admin1][name]),
    AddAdmin1FinalPCode = Table.AddColumn(AddAdmin1FinalName, "pcode", each [Admin1][pcode]),
    AddAdmin1FinalAdminLevel = Table.AddColumn(AddAdmin1FinalPCode, "AdminLevel", each 1),

    // Admin 2
    AddAdmin1Children = Table.AddColumn(AddAdmin1PCode, "Admin2", each [Admin1][children]),
    ExpandAdmin2 = Table.SelectRows(Table.ExpandListColumn(AddAdmin1Children, "Admin2"), each [Admin2] <> null),
    AddAdmin2Id = Table.AddColumn(ExpandAdmin2, "Admin2Id", each [Admin2][id]),
    AddAdmin2Name = Table.AddColumn(AddAdmin2Id, "Admin2Name", each [Admin2][name]),
    AddAdmin2PCode = Table.Buffer(Table.AddColumn(AddAdmin2Name, "Admin2Pcode", each [Admin2][pcode])),

    AddAdmin2FinalId = Table.AddColumn(AddAdmin2PCode, "id", each [Admin2][id]),
    AddAdmin2FinalName = Table.AddColumn(AddAdmin2FinalId, "name", each [Admin0][name] & " -> " & [Admin1][name] & " -> " & [Admin2][name]),
    AddAdmin2FinalPCode = Table.AddColumn(AddAdmin2FinalName, "pcode", each [Admin2][pcode]),
    AddAdmin2FinalAdminLevel = Table.AddColumn(AddAdmin2FinalPCode, "AdminLevel", each 2),

    // Admin 3
    AddAdmin2Children = Table.AddColumn(AddAdmin2PCode, "Admin3", each [Admin2][children]),
    ExpandAdmin3 = Table.SelectRows(Table.ExpandListColumn(AddAdmin2Children, "Admin3"), each [Admin3] <> null),
    AddAdmin3Id = Table.AddColumn(ExpandAdmin3, "Admin3Id", each [Admin3][id]),
    AddAdmin3Name = Table.AddColumn(AddAdmin3Id, "Admin3Name", each [Admin3][name]),
    AddAdmin3PCode = Table.Buffer(Table.AddColumn(AddAdmin3Name, "Admin3Pcode", each [Admin3][pcode])),

    AddAdmin3FinalId = Table.AddColumn(AddAdmin3PCode, "id", each [Admin3][id]),
    AddAdmin3FinalName = Table.AddColumn(AddAdmin3FinalId, "name", each [Admin0][name] & " -> " & [Admin1][name] & " -> " & [Admin2][name] & " -> " & [Admin3][name]),
    AddAdmin3FinalPCode = Table.AddColumn(AddAdmin3FinalName, "pcode", each [Admin3][pcode]),
    AddAdmin3FinalAdminLevel = Table.AddColumn(AddAdmin3FinalPCode, "AdminLevel", each 3),

    Result = Table.Combine({
        AddAdmin0FinalAdminLevel,
        AddAdmin1FinalAdminLevel,
        AddAdmin2FinalAdminLevel,
        AddAdmin3FinalAdminLevel
    })
in
    Result
```

## `GetLocationsByISO`

This function accepts a list of ISO country codes, and will return all the locations that existin in HPC up to admin level 3 for the countries listed. This function makes use of the function [`GetLocationsById`](#GetLocationsById)

```
(Service as text, locationISOs as list) => let
    AllLocations = Json.Document(Web.Contents(Service & "/v2/public/location"))[data],
    FilteredLocations = List.Select(AllLocations, each List.Contains(locationISOs, [iso3])),
    FilteredLocationIDs = List.Transform(FilteredLocations, each [id])
in
    GetLocationsById(Service, FilteredLocationIDs)
```

## `ProcessDisaggregatedAttachment`

This function can take a caseload or indicator attachment JSON Record, and parse the disaggregated data, producing a table with a separate row for each (location, category, metric) combination.

It requires a table of locations (produced by either [`GetLocationsById`](#GetLocationsById) or [`GetLocationsByISO`](#GetLocationsByISO)) to use to lookup the location `name` and `pcode` based on ID.

```pqm
(attachment as record, locations as table) => let
  Values = attachment[attachmentVersion][value][metrics][values],
  Metrics = Values[totals],
  Disaggregated = if Record.HasFields(Values, "disaggregated") then Values[disaggregated] else null
in
  if Disaggregated = null then null else (
    let
      Categories = Disaggregated[categories],
      Locations =
        if List.Count(Disaggregated[dataMatrix]) = List.Count(Disaggregated[locations]) + 1 then
          Disaggregated[locations]
        else
          error Error.Record("Mismatch of rows and location length"),
      RowIndexes = {0..(List.Count(Disaggregated[dataMatrix]) - 1)},
      InitialTable = Table.FromList(RowIndexes, Splitter.SplitByNothing(), { "RowIndex" }),
      AddRow = Table.AddColumn(InitialTable, "row", each Disaggregated[dataMatrix]{[RowIndex]}),
      AddColIndex = Table.AddColumn(AddRow, "ColIndex", each {0..(List.Count([row]) - 1)}),
      ExpandColIndex = Table.ExpandListColumn(AddColIndex, "ColIndex"),
      AddCellValue = Table.AddColumn(ExpandColIndex, "Value", each [row]{[ColIndex]}),
      FilterNullValues = Table.SelectRows(AddCellValue, each ([Value] <> null and [Value] <> 0 and [Value] <> "")),
      AddMetricIndex = Table.AddColumn(FilterNullValues, "MetricIndex", each Number.Mod([ColIndex], List.Count(Metrics))),
      AddCategoryIndex = Table.AddColumn(AddMetricIndex, "CategoryIndex", each Number.RoundDown([ColIndex] / List.Count(Metrics))),
      AddLocationRef = Table.AddColumn(AddCategoryIndex, "LocationRef", each Locations{[RowIndex] - 1}),
      AddCategory = Table.AddColumn(AddLocationRef, "Category", each if [CategoryIndex] < List.Count(Categories) then Categories{[CategoryIndex]}[label] else "Total"),
      AddMetric = Table.AddColumn(AddCategory, "Metric", each Metrics{[MetricIndex]}),
      AddLocationId = Table.AddColumn(AddMetric, "LocationId", each [LocationRef][id]),
      AddLocation = Table.AddColumn(AddLocationId, "Location", each Table.SelectRows(locations, (loc) => loc[id] = [LocationId]){0}),
      AddLocationName = Table.AddColumn(AddLocation, "LocationName", each try [Location][name] otherwise "Broken Location: " & [LocationRef][name] ),
      AddLocationPcode = Table.AddColumn(AddLocationName, "LocationPcode", each try [Location][pcode] otherwise "Broken Location: " & [LocationRef][name]),
      AddLocationAdminLevel = Table.AddColumn(AddLocationPcode, "LocationAdminLevel", each try [Location][AdminLevel] otherwise "Broken Location: " & [LocationRef][name]),
      AddMetricType = Table.AddColumn(AddLocationAdminLevel, "MetricType", each [Metric][type]),
      AddMetricName = Table.AddColumn(AddMetricType, "MetricName", each [Metric][name][en]),
      Result = Table.SelectColumns(AddMetricName, {"Location", "LocationName", "LocationPcode", "LocationAdminLevel", "Category", "MetricType", "MetricName", "Value"})
    in
      Result
  )
```

## `GetPaginatedData`

The HPC API makes use of pagination for many of its endpoints (such as
searching for flows or projects). What this means is that to get a complete set
of certain parts of our data, you need to make multiple requests to our API to
get the individual pages of data.

This is quite a common practice in API design to prevent requests becoming too
large for unbounded data-sets, or prevent requests taking too long to serve.

You can create queries in PowerQuery that dynamically make the appropriate
number of requests to get a complete data-set by using recursion.

We use this utility function to help us create such queries:

```pqm
(Get as function, args) => let
  data = Get(args),
  nextResults = if data[nextArgs] <> null then @GetPaginatedData(Get, data[nextArgs]) else {}
in
  List.Combine({data[items], nextResults})
```

The first argument (`Get`) needs to be a function that:

* accepts an argument that provides enough data for the function to craft an API
  request for a single page (e.g. the URL, or page ID)
* returns a `Record` with the properties:
  * `items`: a `List` of the items for the requested page
  * `nextArgs`: either:
    * `null` (when the current page is the last page, and no more requests are needed)
    * a value that will be passed into the `Get` function to get the next page 

The second argument (`args`) needs to be a value that represents the first page
you would like to fetch, and is passed to `Get` for the first request.

**Note: when fetching data like this, you ALMOST ALWAYS want to use `List.Buffer`
to prevent making an unnecessary number of queries to the server.
(see examples below)**

## `GetAllFlows`

This function makes use of `GetPaginatedData` to get all of the flows for a
particular query.

Note the use of `limit=1000` to increase the number of results per page
(`1000` is the maximum for this endpoint).
This will reduce the number requests that need to be made overall.

```
(query as text) => let
  GetFlowPage = (url as text) => let
    data = Binary.Buffer(Web.Contents(url)),
    json = Json.Document(data)
  in
    [
      items = json[data][flows],
      nextArgs = if Record.HasFields(json[meta], "nextLink") then json[meta][nextLink] else null
    ]
in
  List.Buffer(GetPaginatedData(
    GetFlowPage,
    "https://api.hpc.tools/v1/public/fts/flow?limit=1000&" & query
  ))
```

**Notes:**

* The `query` argument takes the parameters that you would put after the `?`
  in the URL. You can add multiple arguments using `&` as normal.
* You may be surprised that we pass in a URL rather than a page ID for the
  arguments of this function. The reason we do this is because the API handily
  provides the URL that we need to use to get the next page of data, so we can
  use that instead, and simply provide the first URL of the sequence.

So for example, to get all flows for `2019`, you would use it like so:

```pqm
GetAllFlows("year=2019")
```