

This project creates or updates a postgres database for the West Brook data. The major steps are:

# Run the script "updateDatabase.R" 
1. ## Connect to the database
2. ## Import the data files to the database
3. ## Create tables that combine data files into a usable form
4. ## Assert and clean


import_stage
		"import_to_sql.R
		"form_table_deaths.R",
		"form_table_detections.R",
		"form_table_recaptures.R",
		
		"form_table_samples.R",
		"calculate_season_breaks.R",
		"form_table_season_map.R",
		
		"form_table_tags.R",
		"form_table_temperature_discharge.R"
	),
	
	data_table_stage = c(
		"form_data_detections.R",
		"form_data_emigrations.R",
		"form_data_recaptures.R",
		"form_data_seasonal.R",
		"form_data_trap_captures.R",
		"form_data_smolts.R",
		"form_data_tag_history.R",
		"form_data_locations.R"
	),

	assert_stage = c(
		"assert_tag_properties.R",
		"assert_data_errors.R"
	),

	cleaning_stage = c(
		"fix_data_errors.R"
	),

	processing_stage = c(
		"form_per_tag_data.R",
		"form_occasion_points.R",
		"form_occasion_rows.R",
		"form_sample_points.R",
		"form_sample_rows.R"
	),
	state_stage = c(
		"form_state_table.R"
	)
