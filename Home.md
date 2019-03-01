### Installing on Windows (manual)
This guide describes how Cobalt can be installed and configured manually on Windows.

**Download the Cobalt:**

Description |	Download
------------|------------
Binary build for Windows systems (from [GitHub](https://github.com/iLevshevich/Cobalt-UI/releases)) |	[cobalt-windows-x86-1.0.0.1.zip](https://github.com/iLevshevich/Cobalt-UI/releases/download/v1.0.0.1/cobalt-windows-x86-1.0.0.1.zip)

**Install UI:**

From the zip file, extract the folder named Cobalt into **C:\Program Files (x86)\Cobalt** (or somewhere suitable for application files). 

_Folder structure_:
* _Cobalt_:
  * _UI_:
    * Properties:
      * cobalt.properties
      * cobalt.security.xml
    * Cobalt.UI-0.0.1.jar

[**Install Java 1.8**](https://docs.oracle.com/javase/8/docs/technotes/guides/install/install_overview.html)

**Configure UI server:**

_cobalt.properties_:

Parameter |	Description |	Default value
------------|------------|--------------
cobalt.server.port |	UI Server port|	80 
cobalt.client.host |	Cobalt.Service host|	localhost 
cobalt.client.port |	Cobalt.Service port|	15000
cobalt.client.id |	Client GUID|	- 

_cobalt.security.xml_:

* Set username and password
* Set grants to operations

**Run UI server**:

Run _command line interpreter_ as an administrator and run UI server:

> java -Xms1024m -Xmx1024m -XX:+UseG1GC -server -Dcobalt.security.location=%properties_path%\cobalt.security.xml -Dcobalt.properties.location=file:%properties_path%\cobalt.properties -jar %bin_path %\Cobalt.UI-0.0.1.jar

Parameter |	Value
------------|------------
bin_path |	**C:\Program Files (x86)\Cobalt**\UI
properties_path |	**C:\Program Files (x86)\Cobalt**\UI\Properties

**Open browsers**:

* Microsoft Edge (>= IE10)
* Mozilla Firefox
* Google Chrome

> **Link**: http://localhost (Ip/domain name UI server):80 (port UI server)

