Welcome to the esgf-stats-api wiki!
<h2>ESGF RESTful API service for data usage statistics</h2>
<p>The ESGF Stats API service is strictly connected with the ESGF Dashboard component and provides access to the data collected on each ESGF node.</p>
<p> The dashbaord provides a distributed and scalable monitoring framework responsible for capturing usage metrics at the single site level, at the ENES archive level and at the global ESGF level. The Dashboard collects and stores a high volume of heterogeneous metrics, covering aggregated cross and project-specific download statistics as well as the status of the federated archive in terms of published datasets, models and institutes involved.</p>
<p>The Dashboard has a plug-in based architecture composed by (i) an Information Provider, responsible to collect an extended set of data usage information, (ii) a data warehouse system, (iii) a GUI to visualize statistics through a centralized approach.</p>
<h3>Dashboard Information Provider</h3>
<p>The Information Provider, included into the ESGF software stack, can be configured to collect information at the single site level (data node) or to gather statistics from other nodes (collector node).</p>
<p>At the data node level, it retrieves the THREDDS web catalog downloads information, discovers the related metadata from the SOLR service on the reference ESGF index node and aggregates the data into the storage database. At the collector node level, instead, the Information Provider federates the local statistics by querying the ESGF REST APIs service of a set of data nodes.</p>
<p>An extension of the esgcet database was required to properly catalog a huge collection of data and to extract relevant and reliable information to be used as solid support for decision-makers. To this purpose, the data warehouse, supporting the Information Provider, includes not only logging information but also project-specific metadata, geolocation of the clients, status of the published datasets and so on.</p>
<h3>ESGF Stats API</h3>
<p>Below, the list of the APIs available on each data node through which collecting the data usage statistics.
The APIs are divided into three categories: cross-project, project-specific and historical.
<br>
<br>http(s)://&#60;host>:&#60;port>/esgf-stats-api/cmip5/stats-by-space/xml
<br>http(s)://&#60;host>:&#60;port>/esgf-stats-api/cmip5/stats-by-dataset/xml
<br>http(s)://&#60;host>:&#60;port>/esgf-stats-api/cmip5/stats-by-experiment/xml
<br>http(s)://&#60;host>:&#60;port>/esgf-stats-api/cmip5/stats-by-model/xml
<br>http(s)://&#60;host>:&#60;port>/esgf-stats-api/cmip5/stats-by-variable/xml
<br>
<br>http(s)://&#60;host>:&#60;port>/esgf-stats-api/obs4mips/stats-by-space/xml
<br>http(s)://&#60;host>:&#60;port>/esgf-stats-api/obs4mips/stats-by-dataset/xml
<br>http(s)://&#60;host>:&#60;port>/esgf-stats-api/obs4mips/stats-by-realm/xml
<br>http(s)://&#60;host>:&#60;port>/esgf-stats-api/obs4mips/stats-by-source/xml
<br>http(s)://&#60;host>:&#60;port>/esgf-stats-api/obs4mips/stats-by-variable/xml
<br>
<br>http(s)://&#60;host>:&#60;port>/esgf-stats-api/cross-project/stats-by-time/xml
<br>http(s)://&#60;host>:&#60;port>/esgf-stats-api/cross-project/stats-by-space/xml
<br>
<br>http(s)://&#60;host>:&#60;port>/esgf-stats-api/historical-stats/all-projects/xml
<br>http(s)://&#60;host>:&#60;port>/esgf-stats-api/historical-stats/cmip5-project/xml
<br>http(s)://&#60;host>:&#60;port>/esgf-stats-api/historical-stats/obs4mips-project/xml
<br>http(s)://&#60;host>:&#60;port>/esgf-stats-api/historical-stats/cordex-project/xml
<br>http(s)://&#60;host>:&#60;port>/esgf-stats-api/historical-stats-by-continent/all-projects/xml
<br>http(s)://&#60;host>:&#60;port>/esgf-stats-api/historical-stats-by-continent/cmip5-project/xml
<br>http(s)://&#60;host>:&#60;port>/esgf-stats-api/historical-stats-by-continent/obs4mips-project/xml
<br>http(s)://&#60;host>:&#60;port>/esgf-stats-api/historical-stats-by-continent/cordex-project/xml</p>
