The Hyperledger Composer tools for Visual Studio Code include the ability to view a UML version of the 
```bash
composer generator create -a ./dist/iot-coldchain-network.bna -f PlantUML -o .
```

This will create a model.uml file in the current directory.  I recommend changing the extension of the file to _puml_ so that it will use the **Plant** UML editor by default.

Look at the following example for formatting guidance:  ./model-formatted.puml
 * I highly recommend the use of **page** to break the model into appropriate sections

To generate a model based on the puml file, simply right click and select _Export Workspace Diagrams_ .  I've had the best luck with PNG diagrams.