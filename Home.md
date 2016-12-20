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
a) Validates JSON - Converts .NET class into a JSON schema in memory, then validates the JSON against that schema.  
   If it fails, error message will say on what attribute. Feature works like TypeScript, which structures javascript code, except JSON schema structures (strongly) data type)  
b) RoundRobin - Calls the next provider, when the current one is unavailable (after pre-specified retries)  
   Options: Forward (i.e., next provider), and Random (purpose: to avoid being blacklisted by provider)  
c) Provider(s) autodetection  
d) Query limits factored - You specify in json as to not exceed query limit.  
e) Pulls settings from json files, instead of app.config/connection.config  
f) Source and Target don't have to be the same DB (just needs to be the same brand)  
g) MSSQL and MySQL classes are baked into RESTEL.  
h) Created a standardized REST API request/response json/class since there isn't one.  
i) Designed as template - for REST points in general, and for 2 kinds of DB's out of the box: MSSQL, MySQL; more can be added.  
j) package.json sets the defaults of the serviceapi.json; end point query limits & address  

Caveats
-------
a) Doesn't currently take a second request. The service runs once, then stops when HTTP is call complete and DB updated.  
b) Pulls only one record at a time (no batches) from the provider.  
c) Does not currently work with MSBuild or Jenkins.  
d) Has no dev vs prod settings.  
e) Source and Target have to be the same Brand (if source is MySQL, so must be the target).  
f) Only does updates (no inserts/no deletes).  
g) tried adding MongoDB class (doesn't allow stringify commands then execute them,i.e., dynamic t-sql).  

3rd-party libraries (in RESTEL) 
-------------------------------
a) Dapper(.NET) [instead EntityFramework]  
b) Newtonsoft.Json [used to traverse json settings]  
c) Newtonsoft.Json schema [used to validate user json against RESTEL class]  
d) System.Net.Http [REST]  
e) MySQL.data [connect to MYSQL]  
f) System.Data [conntect to MSSQL]  
g) NJsonSchema [used to generate json schema from a .Net class]  


Steps to create a new service
------------------------------
a) Create a new service project  

In client project:  
b) Import the RESTEL project library  
c) Right-click on client project:  
    Add > Reference (Set Referece Manager) > Solution > Projects > RestEL  
d) Right-click on client project:  
    Build Dependencies > Project Dependecies > Projects (client project) > Depends on: "RestEL"  
e) Create one entity class file in "entity" folder (corresponds to DB records to select/update)  
f) Define that entity class's alias (T) in the Program.cs file.  
g) *Create a custom REST provider(s) class file (based on IREST interface) in "providers" folder.  
h) *Set provider & repository specific values the package and serviceapi json files.  
*NOTE:  
REST providers class contains your custom query, with specific provider settings set in the two json files.  
You have to research the provider to the query, and setting info.  

Testing  
-------  
Install scripts on SQL Server (in this order):  
  install_schema.sql  
  install_data.sql  
NOTE: scripts DB are set to 'master'.  

before/after running service, use this script to check lat/lng values update:
  check_or_reset_geocode.sql	
NOTE: You can wipe the lat/lng values with the UPDATE code that is commented out.
