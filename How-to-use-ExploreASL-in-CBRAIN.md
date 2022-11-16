This page will walk through the process of running an ExploreASL task through the CBRAIN interface.

There are two types of inputs that are accepted by ExploreASL on CBRAIN: DICOM (source) or BIDS (rawdata).

## Case 1: BIDS directory

This mode takes either a single BIDS subject, a complete BIDS dataset (top level folder), or an ExploreASL-formatted directory containing a rawdata directory (BIDS format).

### Requirements

- A BIDS-valid collection, either single subject or complete dataset.
- A dataset_description.json, must be provided as a separate input file for single subject.

Select your directory, and if it is not included in the collection, your dataset_description.json, and launch ExploreASL.

### Task Parameters

- **Input folder:** Select your input file collection.
- **Input Type:** Select "BIDS".
- **Subject Quantity:** Select single or multiple depending on the number of subjects in the input collection.
- **Dataset Description JSON:** If your input collection does not contain a dataset_description.json, you can enter this as a separate input.

<img src="https://github.com/dariusvalevicius/ExploreASL-CBRAIN/blob/master/docs/guide/xasl_image_1.png" height="550">

### Import and Processing Modules

- **DCM2NII** and **NII2BIDS** will be automatically disabled.
- Enable **DEFACE** if your data are not already anonymized/defaced.
- Enable **BIDS2LEGACY**.
- Enable **Structural** and **ASL**.
- If your input collection contains multiple subjects, you will be able to enable the **Population** analysis module

<img src="https://github.com/dariusvalevicius/ExploreASL-CBRAIN/blob/master/docs/guide/xasl_image_2.png" height="550">

## Case 2: DICOM Input

ExploreASL offers an option to run directly on DICOM-type input. xASL performs the conversion to BIDS-format data and subsequently performs perfusion analysis. However, this option requires a specific directory structure specified by xASL. Carefully review the [ExploreASL Docs](https://exploreasl.github.io/Documentation/1.9.0/Tutorials-Import/) to set this up correctly.

In general, we recommend that data be converted to the NIfTI file format and organized according to BIDS standards before uploading it to CBRAIN. This data can then be processed with the BIDS use case.

### Requirements

- A file collection matching the directory structure specified by ExploreASL documentation.
- A sourceStructure.json that describes the input data directory structure and naming scheme.
