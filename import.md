#This section imports the data files from .csv files in dataIn/originalData to the database

##import_to_sql.R
Reads .csv files in and creates (first time) or updates raw_* tables in postgres

##form_table_dead.R
creates tags_dead from raw_tags_dead by trimming columns

##form_table_antenna.R
creates tags_antenna from raw_tags_antenna by trimming columns

##form_table_captures.R
creates tags_captures from raw_tags_captures by trimming columns
		
##form_table_samples.R
creates data_sampling from tags_captures by gathering information about unique samples

##calculate_season_breaks.R
creates data_season from data_sampling by estimating breaks between the four seasons

##form_table_season_map.R
creates season_map from data_season which provides a season for each day of the year
		
##form_table_tags.R
creates tags from tags_captures, tags_dead, and tags_antenna by finding unique tags across all detection methods and assigning a new, unique, ordered number to each called tag_number (tag is original PIT id). Tags is a reference table to go between the two labels.

##form_table_temperature_discharge.R
creates data_environmental directly from westbrook_core_environmental_data.csv

creates data_environmental_average from data_environmental which has seasonal means as well as loess temps and discharge for each day of the year

creates data_environmental_with_zst_zsd by combining data_environmental with data_environmental_average and calculating differences between observed values and seasonal means or expected (loess) values


