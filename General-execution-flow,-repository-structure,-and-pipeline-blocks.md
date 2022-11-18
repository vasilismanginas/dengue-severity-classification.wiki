## Repository structure:
```
project
│
└─── scripts
│   │   main_controller.py
|   |   
│   └─── pipeline blocks
|   |   |   event_matching.py
|   |   |   quality_checking.py
|   |   |   feature_extraction.py
|   |   |   model_training.py
|   |   |   ...
│   │
│   └─── utils
│   │
│   └─── unused
│   
└─── data pickles
│   └─── patient_info
│   └─── unusable_data
│   └─── patient_matrix
│   └─── feature_extraction
```


## General execution structure and flow:
The pipeline is run through the `scripts\main_controller` python file, shown in green in the system flowchart diagram below. This sets global parameters
specifying a particular experimental configuration and subsequently executes the pipeline stages (blue modules) sequentially by calling functions from the corresponding scripts in the `scripts\pipeline_blocks` folders. The `scripts\utils` folder contains helper scripts/functions which are used in several points in the pipeline. The `scripts\unused` folder contains outdated files. Also shown in the diagram is a summary of the processes of each pipeline stage as well as access points of the dataset.


<p align="center">
  <img src="https://github.com/vasilismanginas/dengue-severity-classification/blob/main/wiki_images/system_flowchart.png" alt="drawing" width="800" />
</p>


## Pipeline blocks:
- **Quality analysis:** This refers to quality analysis on the patient PPG data that occurs asynchronously / prior to running the pipeline. For each patient, the process includes iterating through the entire PPG signal and noting which segments are unusable from a quality perspective (i.e. the SQIs for an unusable segment are worse than specified threshold values). Thus, for each patient, the process creates a list of the starting times of poor-quality segments. The motivation behind this procedure is that because of the availability of this information, when running the pipeline and examining whether a particular segment of interest for a patient is of acceptable quality, a simple lookup of that patient's unusable data is sufficient to decide whether that segment can be used without repeating quality analysis of the same segments each time the pipeline is ran.

- **Event matching:** Given a clinical event, as specified by the clinical question under consideration, the role of this stage is to iterate through all patients and retain the ones that have experienced this event, and whose PPG was being recorded at the time of occurrence. These two conditions ensure that there is sufficient data to investigate this clinical question for that particular patient. The result of this process is the patient matrix. Each row of the patient matrix currently has (broadly speaking) the following format: `(patient, recording_file_name), time_interval_of_interest, label`. Note that the `label` is required only for supervised settings.

- **Quality checking:** Given a particular row of the patient matrix which includes a segment of interest for a particular patient file, this process examines whether this signal slice includes sufficiently few unusable (poor-quality) segments, and can therefore be used to generate features. If the signal slice has too many segments of unusable quality, then that row is removed from the patient matrix.

- **Feature extraction:** Given a signal segment of respectable quality containing the clinical event (as given by the output of the previous stage), the signal is split into smaller segments, each of which is subsequently transformed into a feature map. In the supervised case, the `feature_map, label` pair is the input to the machine learning model of the next stage. In the unsupervised case the `feature_map` alone is sufficient.

- **Model training:** After splitting the result of the feature extraction stage into training, validation, and testing sets, the model is trained, validated, and tested and performance metrics are produced.