Install Dependencies
+ Install Visual Studio 2017 [Community, Enterprise]
+ Install Node.js [https://npmjs.com]

Enlist in the elfie-arriba Repo  
`git clone https://www.github.com/Microsoft/elfie-arriba`

Check out the wdg-release branch (currently most active)  
`git checkout wdg-release`  

Get Arriba.Web Node Module Dependencies  
`In Directory elfie-arriba\Arriba\Arriba.Web`  
`npm install`  

Build Arriba  
`In Directory elfie-arriba\Arriba\Arriba`  
`Build.cmd`  
`Build.Website.cmd <configFolderPath>`  

Arriba.Web can be customized using Configurations. Pass a configuration folder to Build.WebSite.cmd to integrate that configuration. The configuration must contain a Configuration.jsx file like Arriba\Arriba.Web\jsx\DefaultConfiguration.jsx. Copy it and customize it to change the theme colors, configure the Arriba Service URL it will query, define default queries, listing columns, sort order, and grids, and provide custom details views for particular entities. Other JSX files imported by Configuration.jsx will also be built - use this to import your custom details view classes.