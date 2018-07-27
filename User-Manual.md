Running the Metadata-Manager can be performed by command line by invoking the following line:

```java –jar Metadata-Manager.jar configuration_xml_path gmql_conf_folder```

(assuming the compiled Scala code is in Metadata-Manager.jar)

where:
* configuration_xml_path is the location for the configuration file 
* gmql_conf_folder contains the path to the folder with corresponding variables to start GMQLRepository service.

Optional following arguments can be:
* ```log```: shows the number of executions already performed and stored in the database);
* ```log –n``` (where n is the n-th last execution): the statistical summary for that run is shown. 
Multiple runs can be requested at the same time by separating them with comma. 
For example log -1, 2, 3 will show the last execution’s statistics, 
plus the statistics for the 2 executions done before (if they exist). 
When input numbers are not valid user is notified.
* ```–retry``` Metadata-Manager tries to download the failed files on the local datasets (when download is enabled).


Inside the project, we also provide two other small tools, which can be run in the following ways:
* [Rule Base Generator](Rule-Base-Generator): ```java –jar Metadata-Manager.jar configuration_xml_path gmql_conf_folder``` TODO
* [User Feedback](User-Feedback) ```java –jar Metadata-Manager.jar configuration_xml_path gmql_conf_folder``` TODO
