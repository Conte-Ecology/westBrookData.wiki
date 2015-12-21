Obtains unique tags from tags_captures and pulls immutable attributes from tags_captures,data_stationary_antenna,data_portable_antenna,tags_dead to create data_by_tag

A number of decisions are made during cohort assignment:

If a call was made in the field for the cohort, that call is kept

If not, cohort is assigned based on length at first capture, based on bins for each species, sample, and river determined by looking at histograms (which include known age fish)

If no bins have been assigned for the species, sample, river combo, then the average breaks between ages are taken across all samples in the same season

If the fish is larger than the bins for a trib, then it is assigned based on the west brook bins (i.e., it is assumed that the fish came from the west brook)