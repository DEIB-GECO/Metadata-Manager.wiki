Metadata-Manager is the tool used within GeCo (Data Driven Genomic Computing) projects to manage metadata in several configurable modes.

Metadata can be queried in two ways:
* From a web-interface which allows to locate genomic samples based on metadata selection (WIP). This is based on the organization of metadata into an integrated relational database, based on the Genomic Conceptual Model (GCM). Metadata queries over GCM are made available for general use, independent from the GMQL system.
They produce the URIs of the relevant data in the source repositories.
For details see: Bernasconi A., Ceri S., Campi A., Masseroli M. _Conceptual Modeling for Genomics: Building an Integrated Repository of Open Data_
In: Mayr H., Guizzardi G., Ma H., Pastor O. (eds) Conceptual Modeling. ER 2017 Lecture Notes in Computer Science, vol 10650. Springer, Cham DOI10.1007/978-3-319-69904-2_26 [pdf](http://www.bioinformatics.deib.polimi.it/geco/publications/conceptual_modelling.pdf)
* From GMQL ([http://www.gmql.eu/](http://www.gmql.eu/)). When metadata queries are applied to the GMQL repository and system, they produce sample identifiers in GDM.
For details see: Masseroli M, Pinoli P, Venco F, Kaitoua A, Jalili V, Palluzzi F, Muller H, Ceri S. _GenoMetric Query Language: A novel approach to large-scale genomic data management._ Bioinformatics 2015; 31(12): 1881-1888. DOI: 10.1093/bioinformatics/btv048 [pdf](http://www.bioinformatics.deib.polimi.it/geco/publications/Bioinformatics-2015-Masseroli-1881-8.pdf)

The Metadata-Manager is structured as a six steps process involving: 
- **downloader**:...
- **transformer**
- **cleaner**
- **mapper**
- **normalizer/enrichmer**
- **constraint checker**

Using the **loader** to load metadata into the interfaces, three possible modes are available:
1. metadata are used as they are after transformation;
1. metadata are used as they are after cleaning;
1. cleaned metadata are unified with integrated metadata and converted to a flattened format (using the **flattener**) usable with GMQL.


 systematically import datasets from publicly available databanks towards its integration for GMQL querying. To handle any type of data source, the process of importation has been abstracted into a general structure that can fit potentially any dataset available and import it as a GDM dataset into GMQL. 

GMQLImporter receives a configuration file with the needed information to perform the import. The tool uses a database where records the configuration files used when running and allows easy control of changes in the GMQL repository. Usage is explained in [GMQLImporter Console Manual](https://github.com/DEIB-GECO/GMQL-Importer/wiki/Console-manual).

The overall process is divided in 4 main parts:
1. [__Initialization__](https://github.com/DEIB-GECO/GMQL-Importer/wiki/Initialization)

2. [__Download__](https://github.com/DEIB-GECO/GMQL-Importer/wiki/Download)

3. [__Transform__](https://github.com/DEIB-GECO/GMQL-Importer/wiki/Transform)
  
4. [__Load__](https://github.com/DEIB-GECO/GMQL-Importer/wiki/Load)

Thinking in a complete generic model to describe all the available sources and datasets is not possible, but the main operations needed to achieve correct integration are possible.

For transforming procedure, initially complex data file transformation is not needed, but in the future could be, and this problem has to be addressed. TCGA2BED has the files just as GMQLRepository needs them just not in the order it is desired. ENCODE data files come in .gz containers that have to be extracted, their metadata has to be separated into several files, and source metadata files may be in different formats. At the loading stage, GMQLRepository needs to have the following files for each dataset:
* __Schema__ file describing region data format.
* Set of __region data__ files in GDM compatible format.
* Set of __metadata__ with 1 metadata file for each region data file.

Loading procedure in the development is by using the GMQLRepository interface provided by GMQL project, but any other repository could be used and that flexibility also has to be addressed.

## General domain model

The GMQLImporter module has been divided by the 3 basic operations to be performed in the import process; those ones are download, transform and load. For the transformation procedure, although similarities could be found, because of the variety of different NGS formats and the need of transform those to GDM format, GDMTransformer represents a type of transformation procedure, where a particular set of operations can be defined for each source to transform original files into GDM friendly ones. Same as for downloading procedure, no unique generic way to download datasets from sources is feasible so GMQLDownloader represents a type of downloading procedure, where any particular implementation for downloading different sources can be implemented. The new domain model is the following: 

<img src="https://github.com/DEIB-GECO/GMQL-Importer/blob/master/src/main/scala/it/polimi/genomics/importer/GMQLImporter/Photos/diagrama%20specifications.png"      title="Domain Model"/>

## Sequence diagrams

In this section the main processes for GMQLImporter are defined and also the details for the interaction sequences between the different modules involved in the software execution. The diagrams explain the main desired behavior:

<img src="https://github.com/DEIB-GECO/GMQL-Importer/blob/master/src/main/scala/it/polimi/genomics/importer/GMQLImporter/Photos/secuencia%201.png"      title="Overview Sequence Diagram"/>

The main program loads the configuration from the XML file, with this configuration, the program recreates the sources requested and the datasets for every source. With this structure, iterates on every source for download, transform and load. For the download part, as discussed before, specific operations must be done separately for TCGA2BED and ENCODE, therefore the process of download happens completely separated between both sources. The main program by the giving configurations has to select the needed implementation for “Download process” and “Transform process”. Load process is done always by using GMQLLoader but may be extended to use another GDM repository. The transformation process has a general transformation part and a specific transformation part; in the specific one the files have to be transformed to GDM friendly format. Whilst in the general part, the region data schema and the metadata files are checked for correctness. The next steps shown are subsections of the overall execution and therefore assume the main program’s load of the XML configuration file and the existence of the FileDatabase.

### Download, transform and load

<img src="https://github.com/DEIB-GECO/GMQL-Importer/blob/master/src/main/scala/it/polimi/genomics/importer/GMQLImporter/Photos/secuencia%202.png"      title="Download TCGA2BED Diagram"/>

<img src="https://github.com/DEIB-GECO/GMQL-Importer/blob/master/src/main/scala/it/polimi/genomics/importer/GMQLImporter/Photos/secuencia%203.png"      title="Download ENCODE Diagram"/>

<img src="https://github.com/DEIB-GECO/GMQL-Importer/blob/master/src/main/scala/it/polimi/genomics/importer/GMQLImporter/Photos/secuencia%204.png"      title="Transformation Diagram"/>

<img src="https://github.com/DEIB-GECO/GMQL-Importer/blob/master/src/main/scala/it/polimi/genomics/importer/GMQLImporter/Photos/secuencia%205.png"      title="Loading Diagram"/>