These scripts process imported data into more usable formats by subsetting, combining, and/or reformatting. Each script contains column_code which defines the transformations, many are pass-throughs.

###[form_data_antenna.R] (https://github.com/Conte-Ecology/westBrookData/wiki/form_data_antenna)
Makes data_stationary_antenna and data_portable_antenna from tags_antenna

###form_data_boundary_detections.R
Makes data_boundary_detections from data_antenna, by subsetting for antennas that represent study area boundaries

###form_data_captures.R
Makes data_captures from tags_captures

###form_data_seasonal.R
Makes data_seasonal_captures from data_captures and data_sampling by subsettting to fish captured in seasonal samples

###form_data_trap_captures.R
Makes data_trap_captures from data_captures by subsetting to fish captured in traps

###form_data_smolts.R
Makes data_smolts from data_trap_captures by subsetting to salmon

###form_data_tag_history.R
Makes data_tag_history from data_seasonal_captures, data_trap_captures, and data_boundary_detections to provide detection histories for each tag

Cohorts are assigned to each fish during this step.

###form_data_locations.R
Makes data_locations by reading in "section_table.rds"