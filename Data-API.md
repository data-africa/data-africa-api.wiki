## Contents
* [Introduction](#intro)
* [Query Parameters](#params)
* [Filtering](#filter)
* [Download as CSV](#csv)
* Variables by Dataset
  * [Climate](#climate)
  * [Agriculture (Cell5m)](#cell5m)
  * [Poverty](#poverty)
  * [Health](#health)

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
limit|integer|Limits the number of rows returned by the query.
offset|integer|Number of rows in result by which to offset (i.e skip), useful for pagination.
display_names|`0` or `1`|Show the textual name for any attribute code (as is available).
order|any available column name|Column name to use for ordering the resulting data array.
show (required)|any available [attribute](Attribute API)|A comma-separated list of attributes to show in the query.
sort|`desc` or `asc`|Changes the sort order of the returned data array.
sumlevel (required)|any available sumlevel for the given attribute|This restricts the data fetched to only display the specified sumlevel(s). If more than one "show" attribute is specified, sumlevel must be a comma-separated list with a value for each attribute.
required|any available column name|A comma-separated list of column names to be returned in the query.
year|`latest`, `oldest`, 4-digit year|Filters the returned data to the given year.

## <a name="filter" href="#filter">Basic Filtering</a>

There are two main ways to filter rows in the DataUSA API. One way is through strict equality. For example, if you only wanted to see data for Nigeria (040AF00182):

```
http://api.dataafrica.io/api/join/?show=geo&sumlevel=adm0&required=rainfall_awa_mm,cropland_total_ha&geo=040AF00182
```
