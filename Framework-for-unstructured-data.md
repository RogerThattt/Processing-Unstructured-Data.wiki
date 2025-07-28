Welcome to the Processing-Unstructured-Data wiki!

unstructured data (images, video, text) is a valuable business asset that is unusable by AI/ML algorithms in its raw state. The solution is a systematic process to add structure through annotation, creating a "virtuous cycle" of continuous model improvement.

The Foundational Workflow: A common pattern for productionizing unstructured data involves:

Centralized Data: Storing unstructured data in a cloud lakehouse (e.g., Databricks Delta Lake).
Annotation Platform: Using a dedicated Training Data Platform (TDP) like Labelbox to manage the labeling process. Crucially, the data is referenced in place, not moved or copied.
Human-in-the-Loop: A team of labelers and subject matter experts adds structure (bounding boxes, classifications, etc.) to the data.
Model Training: The newly structured (labeled) data is brought back into the lakehouse to train ML models or for direct analysis.
Model-Assisted Labeling (The Virtuous Cycle): This is the advanced workflow that creates a feedback loop for rapid improvement.

A trained model is used to pre-label new, unseen data.
Humans then act as reviewers or correctors, focusing their effort on the model's mistakes and edge cases, which is far more efficient than labeling from scratch.
These corrections become high-value training data to retrain and improve the model.
Core Tooling & Integration:

Databricks: The lakehouse environment for data storage, processing, and model training.
Labelbox: The platform for defining labeling tasks (Ontology) and managing the human annotation workflow.
LabelSpark: The open-source Python library that acts as the critical bridge, allowing seamless, programmatic interaction between Databricks and Labelbox. It handles sending data for labeling and retrieving the structured annotations back into a Spark DataFrame.
The Data Format: Labeled data is returned in an open, standard JSON format. The LabelSpark library provides utilities to "flatten" this JSON into structured, queryable columns within a Spark DataFrame, making it immediately useful for both SQL-based analytics and ML model training.


