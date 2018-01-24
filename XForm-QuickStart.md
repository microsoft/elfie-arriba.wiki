XForm is a C# data engine, offering breakthrough performance, an easy model for composable, versioned, trustworthy data processing, and an instant search and exploration experience with comprehensive IntelliSense.

To Build XForm:
  - Install NPM from https://nodejs.org/en/download/
  - In XForm.Web, run 'npm install'
  - In XForm, run '..\.nuget\NuGet.exe restore XForm.sln'
  - In XForm, run 'Build.cmd'
  - Add the XForm\bin\x64\Release folder to your system path.

To Run XForm:
  - Choose a local folder to hold the XForm database. 
  - Unzip XForm\XForm.Test\SampleDatabase.zip to use as a sample.
  - To add tabular data, run 'XForm add WebRequest.csv WebRequest Full'
      The raw data will be copied to Source\WebRequest\Full\YYYY.MM.DD HH.MM.SSZ\WebRequest.csv
  - To build a binary format version of the data, run 'XForm build WebRequest'
  - To browse via the Web UI, open an *elevated* prompt, run 'XForm http', and browse to 'http://localhost:5073'
  - In the Web UI, try the following query:
      read WebRequest
      where [HttpStatus] != "200" AND [HttpMethod] = "POST"
  - Type 'WebRequest.FailedPosts' in the name field at the top left and click Save.
  - To get this query result as a CSV, click 'CSV' from the Web UI or run "xform build WebRequest.FailedPosts csv" 

