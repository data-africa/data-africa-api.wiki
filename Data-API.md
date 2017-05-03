## Contents
* [Introduction](#intro)
* [Query Parameters](#params)
* [Filtering](#filter)
* [Download as CSV](#csv)
* Variables by Dataset
  * [Agriculture](#cell5m)
  * [Climate](#climate)
  * [Health](#health)
  * [Poverty](#poverty)

## <a name="intro" href="#intro">Introduction</a>

Let's break down an example data call:

```
http://api.dataafrica.io/api/join?show=geo&sumlevel=all&required=rainfall_awa_mm
```

In its most basic form, all API calls require three parameters: a `show` variable, a `sumlevel` variable, and a `required` variable. In this example we are showing "geo" (that is places) across all sumlevels. Geographies are available at two basic sumlevels: country level (adm0) or province/region level (adm1).

If we only want the country level data, we could ask for:

```
http://api.dataafrica.io/api/join?show=geo&sumlevel=adm0&required=rainfall_awa_mm
```

If we want multiple columns, we can provide a comma-separated list to required:

```
http://api.dataafrica.io/api/join?show=geo&sumlevel=adm0&required=rainfall_awa_mm,cropland_total_ha
```

To pull in names in addition to the codes use `&display_names=1`
```
http://api.dataafrica.io/api/join?show=geo&sumlevel=adm0&required=rainfall_awa_mm,cropland_total_ha&display_names=1
```

## <a name="params" href="#params">Query Parameters</a>
parameter|accepted values|description
:--|:--|:--
display_names|`0` or `1`|Show the textual name for any attribute code (as is available).
limit|integer|Limits the number of rows returned by the query.
offset|integer|Number of rows in result by which to offset (i.e skip), useful for pagination.
order|any available column name|Column name to use for ordering the resulting data array.
required|any available column name|A comma-separated list of column names to be returned in the query.
show (required)|any available [attribute](Attribute API)|A comma-separated list of attributes to show in the query.
sort|`desc` or `asc`|Changes the sort order of the returned data array.
sumlevel (required)|any available sumlevel for the given attribute|This restricts the data fetched to only display the specified sumlevel(s). If more than one "show" attribute is specified, sumlevel must be a comma-separated list with a value for each attribute.
where|[see documentation](#where)|Advanced filtering of columns, similar to the WHERE clause on SQL.
year|`latest`, `oldest`, 4-digit year|Filters the returned data to the given year.

## <a name="filter" href="#filter">Filtering</a>

### Basic Filtering
The simplest way to filter is to specify a column as a query parameter in order to perform strict equality matching. For example, if you only wanted to see data for Nigeria (040AF00182):

```
http://api.dataafrica.io/api/join/?show=geo&sumlevel=adm0&required=rainfall_awa_mm,cropland_total_ha&geo=040AF00182
```

### <a name="where" href="#where">Advanced Filtering</a>
More complicated filters required additional information. If we wanted to retrieve rainfall data only where the rainfall was less than 800mm on average per year, we could use the `where` clause to achieve this query:
```
http://api.dataafrica.io/api/join/?show=geo&sumlevel=adm0&required=rainfall_awa_mm&where=rainfall_awa_mm.rainfall_awa_mm:<800
```

Note the syntax of `variable`.`variable`. The reason for this, is that in complex queries the data may be drawn from multiple tables, and this explicit syntax helps define how the filters should be applied. If we only wanted to see data where the total cropland was less than 500,000 ha:

```
http://api.dataafrica.io/api/join/?show=geo&sumlevel=adm0&required=rainfall_awa_mm&where=rainfall_awa_mm.cropland_total_ha:<5000000
```

## <a name="csv" href="#csv">Download as CSV</a>

To download the data as a CSV, simply add csv into the URL as follows:

```
http://api.dataafrica.io/api/join/csv?show=geo&sumlevel=adm0&required=rainfall_awa_mm&where=rainfall_awa_mm.cropland_total_ha:<5000000
```

## <a name="cell5m" href="#cell5m">Agriculture</a>

|column name|description|
|---|---|
|year|4-digit year value|
|crop|Crop Identifier|
|water_suppply|Water supply for crop growth (irrigated or rainfed)|
|harvested_area |Harvested area (hectacres) |
|value_of_production|Value of production (Intl. $)|

## <a name="climate" href="#climate">Climate</a>

|column name|description|
|---|---|
|year|4-digit year value|
|start_year|4-digit year value|
| geo |Geography|
|rainfall_awa_mm|Annual rainfall total, average for 1990-2015, weighted for croplands (mm/yr)|
|cropland_total_ha|Total cropland area (ha)|
| cropland_rainfallCVgt20pct_ha |Cropland area where rainfall variability (CV) is greather than 20 percent (ha)|
| cropland_rainfallCVgt20pct_pct |Percentage of cropland area where rainfall variability (CV) is greather than 20 percent (ha)|
| cropland_rainfallCVgt30pct_ha |Cropland area where rainfall variability (CV) is greather than 30 percent (ha)|
| cropland_rainfallCVgt30pct_pct |Percentage of cropland area where rainfall variability (CV) is greather than 30 percent (ha)|

## <a name="health" href="#health">Health</a>

|column name|description|
|---|---|
|year|4-digit year value|
|dhs_geo|Geography according to the DHS boundary|
|geo|Geography according to the Cell5M boundary|
|severity|Severity of condition (moderate/severe)|
|condition|Condition (wasted/underweight/stunted)|
|residence|Residence* (urban/rural)|
|gender|Gender* (male/female)|
|proportion_of_children|Proportion of children with the condition|

*_one of gender/residence may be specified at a time but not both_

## <a name="poverty" href="#poverty">Poverty</a>

|column name|description|
|---|---|
|year|4-digit year value|
|poverty_geo|Geography according to the poverty boundary|
|geo|Geography according to the Cell5M boundary|
|poverty_level|Severity of poverty (ppp1/ppp2)|
|hc|Headcount ratio of poverty|
|povgap|Poverty gap ratio|
|sevpov|Poverty severity ratio|
|gini|Gini index|
|totpop|Overall population|
|num|Number of people in poverty|