### Install Dependencies
+ Install Visual Studio 2017 [Community, Enterprise]
+ Install Node.js [https://npmjs.com]

### Enlist in the elfie-arriba Repo  
`git clone https://www.github.com/Microsoft/elfie-arriba`

### Check out the wdg-release branch (currently most active)  
`git checkout wdg-release`  

### Get Arriba.Web Dependencies from Node
In Directory elfie-arriba\Arriba\Arriba.Web:  
`npm install`  

### Build Arriba  
In Directory elfie-arriba\Arriba:   
```
Build.cmd
cd Arriba.Web
node build.js <configFolderPath?>
```

Run 'node build.js' without a folder path to build the default website, which works against a local copy of the service.

Add a configuration folder to change the look, branding, the service URL being queried, default columns and sort order, and other website details. See the comments in [Arriba\Arriba.Web\jsx\DefaultConfiguration.jsx](https://github.com/Microsoft/elfie-arriba/blob/wdg-release/Arriba/Arriba.Web/jsx/DefaultConfiguration.jsx) to see what can be configured.