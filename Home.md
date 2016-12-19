Welcome to the GeocodeService wiki!

Overview
--------
The "GeocodeService" is a .NET service that pulls geocodes (lat/lng) from these two providers: Google and Bing.

However, that service is simply an implementation of a much bigger project.
My "RESTEL" library does most of the work, which is basically a generic 
ETL (no transform) operation using REST. 
(analogous to an SSIS package pulling data from an HTTP call, but very reusable)


Features
--------
a) Validates JSON - Converts .NET class into a JSON schema in memory, then validates the JSON against that schema. </br>
   If it fails, error message will say on what attribute. Feature works like TypeScript, which structures javascript code, except JSON schema structures (strongly) data type)</br>
b) RoundRobin - Calls the next provider, when the current one is unavailable (after pre-specified retries)</br>
   Options: Forward (i.e., next provider), and Random (purpose: to avoid being blacklisted by provider)</br>
c) Provider(s) autodetection 
d) Query limits factored - You specify in json as to not exceed query limit. </br>
e) Pulls settings from json files, instead of app.config/connection.config  </br>
f) Source and Target don't have to be the same DB (just needs to be the same brand)</br>
g) MSSQL and MySQL classes are baked into RESTEL. </br>
h) Created a standardized REST API request/response json/class since there isn't one.</br>
i) Designed as template - for REST points in general, and for 2 kinds of DB's out of the box: MSSQL, MySQL; more can be added.</br>
j) package.json sets the defaults of the serviceapi.json; end point query limits & address

Caveats
-------
a) Doesn't currently take a second request. The service runs once, then stops when HTTP is call complete and DB updated.</br>
b) Pulls only one record at a time (no batches) from the provider</br>
c) Does not currently work with MSBuild or Jenkins</br>
d) Has no dev vs prod settings</br>
e) Source and Target have to be the same Brand (if source is MySQL, so must be the target)</br>
f) Only does updates (no inserts/no deletes)</br>
g) tried adding MongoDB class (doesn't allow stringify commands then execute them,i.e., dynamic t-sql)</br>


3rd-party libraries (in RESTEL) 
-------------------------------
a) Dapper(.NET) [instead EntityFramework]</br>
b) Newtonsoft.Json [used to traverse json settings]</br>
c) Newtonsoft.Json schema [used to validate user json against RESTEL class]</br>
d) System.Net.Http [REST]</br>
e) MySQL.data [connect to MYSQL]</br>
f) System.Data [conntect to MSSQL]</br>
g) NJsonSchema [used to generate json schema from a .Net class]</br>


Steps to create a new service
------------------------------
a) Create a new service project</br>

In client project:</br>
b) Import the RESTEL project library</br>
c) Right-click on client project: </br>
    Add > Reference (Set Referece Manager) > Solution > Projects > RestEL</br>
d) Right-click on client project: </br>
    Build Dependencies > Project Dependecies > Projects (client project) > Depends on: "RestEL"</br>
e) Create one entity class file in "entity" folder (corresponds to DB records to select/update)</br>
f) Define that entity class's alias (T) in the Program.cs file.</br>
g) *Create a custom REST provider(s) class file (based on IREST interface) in "providers" folder </br>
h) *Set provider & repository specific values the package and serviceapi json files.</br>
*NOTE: </br>
REST providers class contains your custom query, with specific provider settings set in the two json files. </br>
You have to research the provider to the query, and setting info.</br>