This page will walk through the process of running an ExploreASL task through the CBRAIN interface.

## Requirements

1) BIDS directory

- A BIDS-valid collection, either single subject or complete dataset.
- A dataset_description.json, must be provided as a separate input file for single subject.

2) DICOM input

- A file collection matching the directory structure specified by ExploreASL documentation.
- A sourceStructure.json that describes the input data directory structure and naming scheme.

## Case 1: BIDS directory

This mode takes either a single BIDS subject, a complete BIDS dataset (top level folder), or an ExploreASL-formatted directory containing a rawdata directory (BIDS format).

Select your directory and launch ExploreASL.

<img src="https://github.com/dariusvalevicius/ExploreASL-CBRAIN/blob/master/docs/guide/xasl_image_1.png" height="550">