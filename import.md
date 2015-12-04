#This section imports the data files from .csv files in dataIn/originalData to the database

##import_to_sql.R
Reads .csv files in and creates (first time) or updates *_RAW tables in postgres

##form_table_dead.R
creates tags_dead from tags_dead_RAW by trimming columns

##form_table_antenna.R
creates tags_antenna from tags_antenna_RAW by trimming columns

##form_table_recaptures.R
creates tags_captures from tags_captures_RAW by trimming columns
		
##form_table_samples.R

##calculate_season_breaks.R
		"form_table_season_map.R",
		
		"form_table_tags.R",
		"form_table_temperature_discharge.R"
