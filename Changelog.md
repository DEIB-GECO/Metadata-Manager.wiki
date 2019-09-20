All notable changes to the database loaded using this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/)

## [1.1] - 2019-09-19
### Added
- In the Biosample table we added the alt_biosample_source_id varchar field, which contains alternative identifiers for biological samples, derived from the source. 
- Field mapped from TCGA source (GRCh38) to alt_biosample_source_id: biospecimen__bio__bcr_sample_barcode
- Field mapped from TCGA source (hg19) to alt_biosample_source_id: biospecimen_sample__bcr_sample_barcode

## [1.0] - 2019-06-11
This corresponds to the first released version of the database 