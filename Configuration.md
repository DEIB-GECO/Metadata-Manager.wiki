Metadata-Manager is designed to receive a configuration XML file with the needed parameters to configure downloading, transforming, cleaning, mapping, enriching,  checking, flattening and loading steps of the datasets, to provide a general approach for the formal creation of this file; 
an XSD schema file is designed to validate any configuration XML file given as input for the tool. 

The schema comprehends a root node where general settings and a source list are stored. 
Sources represent NGS data providers which provide those genomic data and experimental metadata divided in datasets (examples are ENCODE, TCGA, GDC, Roadmap Epigenomics).
Each source contains a list of datasets.
After processing each dataset represents a GDM dataset where every sample has a region data file and a metadata and every sample share the same region data schema. 
The configuration XSD is organized in a tree structure which starts from the root node. At this level a list of sources is contained. Each source can feature multiple datasets.

Below we show the details of XSDs for these three levels, in addition to the XSD of the _parameter_ element, which contains basic information to be read by the single steps of the procedure.

Note that we allow for enabling/disabling each step of the process at different granularities. E.g. the XML element ```downloader_enabled``` is present at the level of the entire repositories (i.e., for all sources), at the level of a single source (i.e., for all the datasets from that origin), and at the level of a single dataset (i.e., the smallest organizational unit in this project).




![overall s](images/xml_wiki.png "overal process")

* __root__: contains general settings and a list for sources to import.
* __settings__: 
  * __base_working_directory__: folder used to save downloaded, transformed, cleaned and flattened files.
  * __download_enabled__, ..., __load_enabled__: flags used to enable separate steps of the overall process.		
  * __parallel_execution__: flag to enable execution with single thread processing or multi-thread processing.	
* __source_list__: collection of sources to be imported.

![source](images/xml_wiki_source.png "source")

  * __source__: represents an NGS databank, contains basic information for the process.
  * __name__: identification for the source.		
  * __url__: address of the source.
  * __source_working_directory__: 	sub directory where the source’s files will be processed.
  * __downloader__, __transformer__, __loader__: indicate the specific classes to be used to perform respectively downloading, transforming and loading.
   * __download_enabled__, ..., __load_enabled__: flags used to enable separate steps of the overall process for a specific source.	
  * __parameter_list__: collection of parameters regarding different steps of the process.
  * __dataset_list__: 	collection of datasets to import from the source.
  
  Example parameters used at the source level are used to:
 * know which user in gmql is going to be imported
 * define the metadata name separation characters
 * compose the URLs to download list of files from sources
 * filter useless/wrong files from such lists (e.g. Useless: files from Encode with no biological replicates, Wrong: files from Encode with assembly different from the one specified)
 * specify the extensions of produced files
 * specify location of Rule Base for _Cleaning_ step
 * specify location of Mappings Base for _Mapping_ step 
  
  
  ![dataset](images/xml_wiki_dataset.png "dataset")
  
  * __dataset__: represents a set of samples that share the same region data schema and the same types of experimental or clinical metadata.
  * __name__:	identifier for the dataset.
  * __dataset_working_directory__: sub-folder where the download and transformation of this dataset is performed.		
  * __schema_url__: address where the schema file can be found.		
  * __schema_location__: indicates whether the schema is located in FTP, HTTP or LOCAL destination.		
   * __download_enabled__, ..., __load_enabled__: flags used to enable separate steps of the overall process for a specific dataset.		
  * __parameter_list__: list of dataset specific parameters for downloading, transforming or loading this dataset.
  
  Example parameters used at the dataset level are used to:
  * specify loading name and description for the dataset
  * specify the source URL to retrieve the files interesting for the specific dataset
  
  
   ![dataset](images/xml_wiki_parameter.png "dataset")
  
  
  * __parameter__: defines specific information for a source or a dataset, this information is useful for downloading, transforming or loading procedures.	
  * __key__: is the name for the parameter, its identifier.
  * __value__: parameter information.
  * __description__: explains what the parameter is used for.
  * __type__: optional tag for the parameter.
  
 
  
   Note that newer modules can be added to configurations and different parameters could emerge in the future as addition of other sources and datasets to the project is ongoing.