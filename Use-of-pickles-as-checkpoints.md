The pipeline is currently set up with checkpoints at each stage, meaning that if a particular configuration of a stage has been executed at some time in the past, then the result is loaded automatically through the corresponding pickle file located in the data_pickles folder. For example, if we are investigating shock events and event matching for shock events has been done in the past, then the result of the event matching process (i.e. the patient matrix) already exists, and we just have to load it. If the process has not been ran in the past, then it gets executed, and the result of that stage is saved in a pickle file after the process is completed, so that it can be loaded in the future to avoid repeating identical work.

Naturally, different pickles exist for each of the stages, and are dependent on the parameters relevant for that stage. For example, the event matching pickle should contain information as to whether it refers to the adult or the children cohort. Equivalently, the feature extraction pickle should contain information about the feature extraction algorithm used to generate it. This information is currently stored in the file name. In the list below we expand on the use of different pickles and break down their naming conventions. Note that this is the initial implementation for the naming conventions and so they are most likely unfit for all clinical questions being investigated and are therefore subject to change based on the question.

patient_info: The pickle in this folder attempts to include all of the information from the clinical dataset that is deemed potentially useful for all patients. Currently, for a given patient this contains information on the periods of PPG recording, as well as on the events that occurred (such as shock, fluid administration etc.). This pickle is not generated from scripts in this repository, and does not depend on parameters, and so there is only one of its kind.

unusable_data: The pickles in this folder are the results of the quality analysis stage.

Naming convention: unusable_data_{cohort_of_interest}_{unusable_segment_length_samples}_{num_rows_to_read}.pkl

cohort_of_interest: Refers to either the adult or children cohort.
unusable_segment_length_samples: Refers to the length of the segment that SQIs are being calculated on for quality checking.
num_rows_to_read: efers to how much of a patient's PPG is being quality checked. Theoretically, this should always be 'None' to indicate that the entire PPG recordings are being checked; this field was added for purposes of speed of testing.
patient_matrix: The pickles in this folder are the results of the event matching stage.

Naming convention: patient_matrix_{cohort_of_interest}_{event_type}_{window_size_milliseconds}.pkl

cohort_of_interest: Refers to either the adult or children cohort
event_type: Refers to the type of event that patients are being matched with (e.g. shock, reshock, follow-up etc.)
window_size_samples: Refers to the time period that we are interested in before and after an event occurrence (measure in samples).
feature_extraction: The pickles in this folder are the results of the feature extraction stage.

Naming convention: train_and_val_data_{cohort_of_interest}_{event_type}_{window_size_samples}_{fe_segment_length_samples}.pkl

cohort_of_interest: Refers to either the adult or children cohort
event_type: Refers to the type of event that patients are being matched with (e.g. shock, reshock, follow-up etc.)
window_size_samples: Refers to the time period that we are interested in before and after an event occurrence (measure in samples).
fe_segment_length_samples: Refers to the length of the segments that we slice the signal into to produce training samples. For example, a 10-minute signal could be sliced into 10-second (1000-sample) segments prior to applying a feature extraction algorithm.