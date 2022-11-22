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
```

**IMPORTANT:** Due to time constraints of the project the ```baseline-models``` branch was never merged into ```main```. For this reason, ```main``` currently utilizes only CNN models, while the remaining machine learning models (decision tree, random forest, SVM, and MLP models) are implemented only in the ```baseline-models``` branch.