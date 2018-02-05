XForm is a C# data engine offering breakthrough performance, composeable data processing, moment-in-time versioned reports across sources, and an instant search and exploration experience with comprehensive IntelliSense.

To Build XForm:
  - Install Visual Studio 2017 Community+, including the 'Desktop development with C++' workload and the 'Windows 10 SDK (10.0.15063.0) for Desktop component.
  - Install NPM from https://nodejs.org/en/download/
  - In XForm.Web, run 'npm install'
  - In XForm, run '..\\.nuget\NuGet.exe restore XForm.sln'
  - In XForm, run 'Build.cmd'
  - The build outputs are placed in XForm\bin\x64\Release.


To Run XForm:
  - Build XForm or get the latest [Release](https://github.com/Microsoft/elfie-arriba/releases), and add the binaries to your system path.
  - Choose a local folder to hold the XForm database. 
  - Unzip XForm\XForm.Test\SampleDatabase.zip to use as a sample.
  - To add tabular data, run 'XForm add WebRequest.csv WebRequest Full'.
      The raw data will be copied to Source\WebRequest\Full\YYYY.MM.DD HH.MM.SSZ\WebRequest.csv
  - To build a binary format version of the data, run 'XForm build WebRequest'
  - To browse via the Web UI, open an *elevated* prompt, run 'XForm http', and browse to 'http://localhost:5073'
  - In the Web UI, try the following query:
      read WebRequest
      where [HttpStatus] != "200" AND [HttpMethod] = "POST"
  - Type 'WebRequest.FailedPosts' in the name field at the top left and click Save.
  - To get this query result as a CSV, click 'CSV' from the Web UI or run "xform build WebRequest.FailedPosts csv" 


XForm Basics:

  - XForm works with data as files in the local file system, a file share, or in cloud storage. Data is cached locally in a 'root' folder.
  - XForm imports and exports data in tabular formats [CSV, TSV, and tabular JSON], or you can implement your own readers and writers. Tabular data is stored in the **Source** folder.
  - XForm converts tabular data into a binary format to provide faster search and processing. Only columns the query requires are downloaded and loaded. Binary format tables are stored in the **Table** folder by table name.
  - XForm queries are written in a language called 'XQL', and are stored in the **Config** and **Query** folders.
  - Queries in the Config folder will have a binary format table with a matching name created with the results.
  - Queries in the Query folder will run dynamically only.
  - Queries begin with 'read <TableName>', which can read a tabular source or the results of any other query or config.
  - XForm provides comprehensive IntelliSense in the Web UX or the interactive command line.