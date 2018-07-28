The Hyperledger Composer tools for Visual Studio Code include the ability to view a UML version of the blockchain network.  The following steps allow you to customize the default format of the model, but must be re-done each time you want to capture changes to your business network definition in the model.

```bash
composer generator create -a ./dist/iot-coldchain-network.bna -f PlantUML -o .
```

This will create a model.uml file in the current directory.  I recommend changing the extension of the file to _puml_ so that it will use the **Plant** UML editor by default.

Look at the following example for formatting guidance:  [model-formatted.puml](developerWorks/iot-coldchain-network/model-formatted.puml)
 * I highly recommend the use of **page** to break the model into appropriate sections

To generate a model based on the puml file, simply right click and select _Export Workspace Diagrams_.  I've found the generator work best with PNG diagrams.

![Blockchain Network - Part 1](https://github.com/donbr/developerWorks/blob/master/out/iot-coldchain-network/model/composer%20page%201.png)

![Blockchain Network - Part 2](https://github.com/donbr/developerWorks/blob/master/out/iot-coldchain-network/model/composer%20page%202.png)