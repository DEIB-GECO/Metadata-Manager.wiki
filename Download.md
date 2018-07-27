In this step the connection to the source’s server is carried out, allowing the download of
the files that compose the desired dataset. The download has to ensure only needed files are downloaded, in short, not to download the same file 2 times when updating the local copy of the data and to know which files are outdated or the ones that are no longer used in the source’s datasets. For this management, the source should provide ideally with file size, file last modification date and the file’s hash but even with one of those attributes the updating process could be done.
Download procedure depends more in the source than the dataset itself, therefore different download methods can be implemented for different sources.

If the download method needed for getting the files from a source is not available, a GMQLDownloader module can be implemented and integrated with the solution, and by giving corresponding parameters for the download, the GMQLImporter tool can get newer or better versions of the downloading procedures. The goal of the download section is to get all the needed files from the source to import the requested datasets. For developing a GMQLDownloader class some requirements have to be achieved in order to correctly integrate it into GMQLImporter:
You must import it.polimi.genomics.importer.FileDatabase.{FileDatabase, STAGE} and develop your GMQLDownloader implementing all the following steps in the “download” and “downloadFailedFiles methods inherited

  * __Get source id__
  
     val sourceId = FileDatabase.sourceId(source.name)
     val stage = STAGE.DOWNLOAD
     
  * __Get dataset id__
  
     for(dataset in source)
        val datasetId = FileDatabase.datasetId(sourceId,dataset.name)
        
  * __Mark dataset for comparison__ (only in download and not in download failed files)
  
        FileDatabase.markToCompare(datasetId,stage)
        
  * __Get file id and real filename__
  
     for(file in dataset)
     
		      val fileId = FileDatabase.fileId(datasetId, url,stage, candidateName)
        val fileNameAndCopyNumber = FileDatabase.getFileNameAndCopyNumber(fileId)
        val filename = if (fileNameAndCopyNumber._2 == 1)
           fileNameAndCopyNumber._1
           Else
              fileNameAndCopyNumber._1.replaceFirst("\\.", "_" +fileNameAndCopyNumber._2 + ".")
              
  * __Check if update the file__
  
		if (FileDatabase.checkIfUpdateFile(fileId,md5sum,fileSize,lastUpdate))
  
  * __Mark file as updated or failed__
  
  if(downloadOK)
     FileDatabase.markAsUpdated(fileId, localFileSize)
  else
     FileDatabase.markAsFailed(fileId)
     
  * __Mark dataset outdated files__ (only in download and not in download failed files)
  
     FileDatabase.markAsOutdated(datasetId,stage)
     
     
     
     Same as for downloading procedure, no unique generic way to download datasets from sources is feasible 
     so GMQLDownloader represents a type of downloading procedure, where any particular implementation for 
     downloading different sources can be implemented.