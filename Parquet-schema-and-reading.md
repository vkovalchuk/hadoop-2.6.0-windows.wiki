## Why this page

The problems with writing parquet code so far:
 * It's hard to google good samples of schema;
 * It's hard to see working "write" sample code;
 * I did not find working "read" sample code.

## LIST
The following schema works (allows reading by Spark):

	optional group items (LIST) {
		repeated group item {
			required binary name (UTF8);
			required binary type (UTF8);
			optional double minValue;
			optional double maxValue;
		}
	}

Also not https://github.com/Parquet/parquet-mr/issues/290 
Incompatible schema for maps between hive and pig
(seems also manifested as ([Error access the map data type column(parquet) in spark-sql](https://forums.databricks.com/questions/1152/error-access-the-map-data-type-columnparquet-in-sp.html))

## Write LIST sample code

	Group items = parentGroup.addGroup("items");
	for (Item c : parent.getItems()) {
		items.addGroup("item")
			.append("name", c.getName())
			.append("type", c.getType());
	}
