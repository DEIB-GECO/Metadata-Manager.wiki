## What is Metadata-Manager?

Metadata-Manager is a tool used within GeCo (Data Driven Genomic Computing) projects to manage metadata in several configurable modes.

Through the Metadata-Manager pipeline metadata are made available for all genomic datasets used in GeCo and can be queried in two ways:
* From a web-interface which allows to locate genomic samples based on metadata selection. This is based on the organization of metadata into an integrated relational database, based on the Genomic Conceptual Model (GCM). Metadata queries over GCM are made available for general use, independent from the GMQL system.
They produce the URIs of the relevant data in the source repositories.
For details see: [Bernasconi et al. 2017](http://www.bioinformatics.deib.polimi.it/geco/publications/conceptual_modelling.pdf)
**[This interface is currently a work in progress]**
* From the GenoMetric Query Language (GMQL), whose interface is available at [http://www.gmql.eu/](http://www.gmql.eu/). 
When metadata queries are applied to the GMQL repository and system, they produce sample identifiers in GDM.
For details see: [Masseroli et al. 2015](http://www.bioinformatics.deib.polimi.it/geco/publications/Bioinformatics-2015-Masseroli-1881-8.pdf)

  
The Metadata-Manager is structured as a six steps process involving: 
- **Downloader**: imports metadata at the repository site;
- **Transformer**: translates metadata to raw attribute-value pairs;
- **Cleaner**: produces a collection of clean metadata pairs for each source;
- **Mapper**: extracts information from cleaned pairs and adds it to GCM;
- **Normalizer/Enricher**: normalizes GCM values (resorting to generic term-ids that may take specific sets of values) and enriches them (by means of external ontologies);
- **Constraint Checker**: checks the consistency of the database content with respect to integrity constraints.

Using the **Loader** to load metadata into the interfaces, three possible modes are available:
1. metadata are used as they are after transformation;
1. metadata are used as they are after cleaning;
1. cleaned metadata are unified with integrated metadata and converted to a flattened format (using the **Flattener**) usable with GMQL.

![overall process](images/process_wiki.png "overall process")

To run the applications included in this project, please refer to [User Manual](User-Manual)

To configure the execution of the Metadata-Manager receives an XML configuration file with the needed information to perform the overall process. 
To record the running configurations, the tool uses a database, which allows easy control of changes in the process.
For an overview of the **configuration file** can be found at: 
[Configuration](Configuration)








