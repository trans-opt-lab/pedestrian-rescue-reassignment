# Dynamic rescue assignment during pedestrian evacuation

[Download the raw simulation data](Rescue-raw-data.zip)

## Description

The dataset contains raw simulation outputs, experimental parameters, recorded random seeds and field definitions for a study of dynamic rescue assignment during pedestrian evacuation. The files contain run-level observations, event logs, decision timings and matching-level scenario costs. The main experiment covers 102,000 policy runs, including two incomplete runs. The archive excludes statistical summaries across runs, hypothesis test results, processed plotting data and all computer code.

The file inventory describes each table. The field guide gives units, definitions and fixed settings. The parameter table links experimental conditions to seed sets. Run identifiers have been added to the three event logs. Files from parallel batches have been combined without changing the recorded outcomes.

## Data use

Extract the archive and read fields.txt and inventory.csv. Match each experimental setting in parameters.csv to the corresponding list in seeds.csv using seed_set. Use the recorded seed and experimental setting to identify corresponding observations across policies. The computational comparisons in runs.csv and budgets.csv share five arms. Missing outcomes for incomplete runs are not zeros. The archive does not provide software for generating new trajectories.

## SHA-256

    0e046398804e5341ffebac8da995a9e6d1fbf01a1ed344dd903ffcb0fc1e6937  Rescue-raw-data.zip
