Here's how to get Arriba and the website running on your machine with sample CSV data in under five minutes.

## [Enlist and Build Arriba](https://github.com/Microsoft/elfie-arriba/wiki/Arriba-Enlist-and-Build)

## Build Arriba Tables from your CSV data. 
Your rows must have a unique ID which is the first column.
Arriba will automatically create columns based on the data seen and will infer the column types.
You can "decorate" existing rows with new columns or "append" rows from multiple sources.
All columns are sorted and indexed by default, for instant search.

From a Command Prompt:  
`PUSHD ~\elfie-arriba\Arriba`  
`bin\Release\Arriba.Csv.exe /mode:build /table:Rates /csvPath:"Databases\Walkthrough\PowerRatesByZIP.csv /maximumCount:60000`  
`bin\Release\Arriba.Csv.exe /mode:decorate /table:Rates /csvPath:"Databases\Walkthrough\PopulationByZIP.csv`  

[[https://github.com/Microsoft/elfie-arriba/blob/master/images/Arriba_CsvCrawl.PNG|alt=Command Line showing Arriba.Csv commands]]




You can pass /settings to control column types, indexing rules, and permissions of the resulting table.
You can also add data to Arriba tables directly via the HTTP service, which isn't shown here.

## Run the Arriba service locally
From an *elevated* command prompt (so it can open a port):  
`PUSHD ~\elfie-arriba\Arriba\bin\Release`  
`Arriba.Server.exe`  

Arriba is usually hosted by IIS using the Arriba.IIS site, but the exe is useful for quick local use.

## Run the Website locally
From a command prompt:  
`PUSHD ~\elfie-arriba\Arriba\Arriba.Web`  
`npm start`  

Browse to http://localhost:8080



