# Reference
Hyperledger Composer Documentation site - [Composer Generator CLI](https://hyperledger.github.io/composer/latest/reference/composer.generator.create.html)
* I'm happy to report that the documentation for this very useful feature is getting much better

# Generating the UML Model

The Hyperledger Composer tools for Visual Studio Code include the ability to view a UML version of the blockchain network.  This is useful for very simple and trivial networks, but for more complicated networks it doesn't effectively communicate the key participants, assets, and transactions involved.

The following steps allow you to customize the default format of the model, but must be re-done each time you want to update your model to reflect changes in your business network definition.

```bash
composer generator create -a ./dist/iot-coldchain-network.bna -f PlantUML -o .
```

This will create a model.uml file in the current directory.  I recommend changing the extension of the file to _puml_ so that when you open the file it will use the **PlantUML** editor by default.

Look at the following example for formatting guidance:  [model-formatted.puml](../../blob/master/iot-coldchain-network/model-formatted.puml)
 * I highly recommend the use of the **newpage** keyword to break the model into appropriate sections

To generate a model in Visual Studio Code based on the puml file, simply right click and select _Export Workspace Diagrams_.  I've found that the generator works most reliably with PNG diagrams.

![Blockchain Network - Part 1](https://github.com/donbr/developerWorks/blob/master/out/iot-coldchain-network/model/composer%20page%201.png)

![Blockchain Network - Part 2](https://github.com/donbr/developerWorks/blob/master/out/iot-coldchain-network/model/composer%20page%202.png)