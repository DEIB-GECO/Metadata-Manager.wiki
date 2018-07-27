Transformation in this context means to modify the data to be queried seamlessly not caring about the source’s differences, an important step for the correct transformation is done at metadata level, where the metadata names have to be standardized by modifying them if needed. Following this logic, the metadata from different sources could be used equally when the real attribute represented by it is the same or can be related. GMQLImporter gives the general tools for the correct transformation of the region data and their metadata. First ensures the genomic data and their metadata are in a GDM compatible format therefore performs if needed modification of the original sources’ files into GDM format. Once the NGS data and metadata are GDM friendly the transformation process checks for the region data to fulfill the dataset schema and the metadata to be revised and modified if needed for importing it. The transformation into GDM depends in the source’s original files thus different transformation to GDM methods can be implemented, while the checking for schema file, and standardization of metadata or region data are done always for GDM files. The transformation process is divided then in the step to transform into GDM and after the standardization of the files.

If the transform method needed for transforming original file format into bed is not available, a GMQLTransformer module can be implemented and integrated with the solution, and by giving corresponding parameters for the transformation, the GMQLImporter tool can get newer or better versions of the transforming procedures. The goal of the transform section is to change the files format into bed format for erevy file in the requested datasets. 
GMQLImporter gives the GMQLTransformer trait that holds the methods transform and getCandidateNames that have to implemented to integrate correctly into GMQLImporter. The method transform must transform one file from the downloaded files into one bed file. For managing multiple files that are created from a single file, the method getCandidateNames must be implemented, this method gets the original file name and then must return all the files that output from it.
You must import it.polimi.genomics.importer.FileDatabase.{FileDatabase, STAGE} and develop your GMQLTransformer implementing all the following steps in the “transform” and “getCandidateNames” methods inherited:

* __getCandidateNames__

Method receives the file name, the dataset where it belongs and the source of the dataset, and must return a List[String] with the names of the files that output from the input file.

* __transform__

By receiving the source, original path, destination path, original file name and destination file name must transform the original file located in the original path into a bed file with destination name in destination path and return a boolean value indicating wether the transformation was done correctly. The FileDatabase file status management is done in the generic step of the transformation. An example of this generic step is the [metadata replacement for ENCODE](https://github.com/DEIB-GECO/GMQL-Importer/wiki/Metadata-replacement-for-ENCODE-in-GMQLImporter), where known complex metadata names are replaced for easy to read ones.




 For the transformation procedure, 
although similarities could be found, because of the variety of different NGS formats and the need of transform 
those to GDM format, GDMTransformer represents a type of transformation procedure, where a particular set of 
operations can be defined for each source to transform original files into GDM friendly ones. 


For transforming procedure, initially complex data file transformation is not needed, 
but in the future could be, and this problem has to be addressed. 
TCGA2BED has the files just as GMQLRepository needs them just not in the order it is desired. 
ENCODE data files come in .gz containers that have to be extracted, 
their metadata has to be separated into several files, 
and source metadata files may be in different formats. 
At the loading stage, GMQLRepository needs to have the following files for each dataset:
* __Schema__ file describing region data format.
* Set of __region data__ files in GDM compatible format.
* Set of __metadata__ with 1 metadata file for each region data file.