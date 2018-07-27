GMQLImporter reads its configuration file, gets the sources and datasets that are going to be imported and it registers them into the database. This process is general for any source.

GMQLImporter is designed to receive a configuration XML file with the needed parameters to perform the initialization, downloading, transforming and loading steps of the datasets, to provide a general approach for the formal creation of this file; an XSD schema file is designed to validate any configuration XML file given as input for the tool. The schema comprehends a root node where general settings and a source list are stored. Sources as seen before, represent NGS data providers which provide those genomic data and experimental metadata divided in datasets, each source contains a list of datasets, each dataset after processing, represents a GDM dataset where every sample has a region data file and a metadata and every sample share the same region data schema. The configuration XSD is organized in a tree structure starting from the root node, passing through the sources and ending in the datasets as shown below:
<img src="https://github.com/DEIB-GECO/GMQL-Importer/blob/master/src/main/scala/it/polimi/genomics/importer/GMQLImporter/Photos/XSD%20root%20node.png"      title="Root Node"/>

* __root__: contains general settings and a list for sources to import.
* __settings__: general settings for the program execution.
  * __base_working_directory__: folder where the importer will use during execution.
  * __download_enabled__: indicates if download process will be executed.		
  * __transform_enabled__: indicates if transformation process will be executed.		
  * __load_enabled__: indicates if loading process will be executed.			
  * __parallel_execution__: indicates if the whole execution is run in single thread processing or multi-thread processing.	
* __source_list__: collection of sources to be imported.
<img src="https://github.com/DEIB-GECO/GMQL-Importer/blob/master/src/main/scala/it/polimi/genomics/importer/GMQLImporter/Photos/XSD%20source%20node.png"      title="Source Node"/>

  * __source__: represents an NGS databank, contains basic information for downloading, transforming and loading process.
  * __name__: identification for the source.		
  * __url__: address of the source.
  * __source_working_directory__: 	sub directory where the source’s files will be processed.
  * __downloader__: indicates the downloading process to be performed to download the samples from this source.
  * __transformer__: indicates the transformation process to be performed to change the source samples into GDM compatible files for interoperability.		
  * __loader__: indicates the responsible for loading the processed data into a GDM 		repository.		
  * __download_enabled__: indicates if this source is going to be downloaded from the source.	
  * __transform_enabled__: indicates if transformation process is executed for this source.	
  * __load_enabled__: indicates if loading into GDM repository is executed for this source.	
  * __parameter_list__: collection of parameters for downloading or loading the source.	
  * __dataset_list__: 	collection of datasets to import from the source.
  <img src="https://github.com/DEIB-GECO/GMQL-Importer/blob/master/src/main/scala/it/polimi/genomics/importer/GMQLImporter/Photos/XSD%20dataset%20node.png"      title="Dataset Node"/>
  
  * __dataset__: represents a set of samples that share the same region data schema and the same types of experimental or clinical metadata.
  * __name__:	identifier for the dataset.
  * __dataset_working_directory__: subfolder where the download and transformation of this dataset is performed.		
  * __schema_url__: address where the schema file can be found.		
  * __schema_location__: indicates whether the schema is located in FTP, HTTP or LOCAL destination.		
  * __download_enabled__: indicates if the download process will be performed for this dataset.	
  * __transform_enabled__: indicates if the transformation process will be performed for this dataset.		
  * __load_enabled__: indicates if the loading process will be executed for this dataset.		
  * __parameter_list__: list of dataset specific parameters for downloading, transforming or loading this dataset.
  <img src="https://github.com/DEIB-GECO/GMQL-Importer/blob/master/src/main/scala/it/polimi/genomics/importer/GMQLImporter/Photos/XSD%20parameter%20node.png"      title="Parameter Node"/>
  
  * __parameter__: defines specific information for a source or a dataset, this information is useful for downloading, transforming or loading procedures.	
  * __key__: is the name for the parameter, its identifier.
  * __value__: parameter information.
  * __description__: explains what the parameter is used for.
  * __type__: optional tag for the parameter.
  
  The xml file is used to setup the complete importing procedure, during the initialization of GMQLImporter, the xml file is read and used to gather the corresponding downloaders and transformers to get and deliver the datasets requested in GDM format. The sources to be imported have to be in the xml file with the same structure of datasets that requested for GMQL. this sources with the datasets are stored in in the GMQLImporter’s database and from there the downloading, transform and load processes acquire the required parameters to perform the correct import. Newer modules can be added and different parameters will emerge in the future as other sources and datasets are added to the project.