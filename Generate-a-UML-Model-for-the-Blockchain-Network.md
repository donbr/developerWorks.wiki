# Reference
* Hyperledger Composer Documentation site - [Composer Generator CLI](https://hyperledger.github.io/composer/latest/reference/composer.generator.create.html)
* [PlantUML - Class Diagram Reference](http://plantuml.com/class-diagram)

# Generating the UML Model

The Hyperledger Composer tools for Visual Studio Code include the ability to view a UML version of a blockchain network.  This is useful for very simple and trivial networks, but for more complicated networks it doesn't effectively communicate the key participants, assets, and transactions involved.

The following steps allow you to customize the default format of the model, but must be re-done each time you want to update your model to reflect changes in your business network definition.

## Using Composer CLI Tools
* uses the Business Network Archive file

### Steps
```bash
composer generator create -a ./dist/iot-coldchain-network.bna -f PlantUML -o .
```

### Result
* creates a model.uml file in the current directory
* I recommend changing the extension of the file to _puml_ so that when you open the file it will use the **PlantUML** editor by default.

## Using Visual Studio Composer extension
* uses the source CTO Business Network Definition file

### Steps
* right click the CTO model file in Visual Studio Code and select **Generate UML** from the context menu that pops up

### Results
* creates a composer.puml file in a temporary location on your computer.
   * for me the file showed up in the background of the Visual Studio editor, and needed to be manually saved as a local file in my project workspace

NOTE:  at the time I tested it, this functionality seemed experimental.  The specific versions of the VS Code extensions installed on my system:
* Hyperledger Composer - v.0.19.12
* PlantUML - v2.8.4

# Customize the Model
* I've found that this is required in order to:
  * improve layout and level of detail to make the model understandable
  * use the **Export Workspace Diagrams** functionality - the unedited version of the _puml_ file for more complex Blockchain Networks typically has issues when trying to export diagrams (either fails or is truncated)

## Steps
* I highly recommend the use of the **newpage** keyword to break the model into appropriate sections
  * Look at the following example for formatting guidance:  [model-formatted.puml](../../blob/master/iot-coldchain-network/model-formatted.puml)
* Additional formatting and keyword information is available from the [PlantUML reference documentation](http://plantuml.com/class-diagram) 

# Generate UML Diagrams

## Steps
* To generate a model in Visual Studio Code based on the puml file, simply right click and select _Export Workspace Diagrams_
* I've found that the generator works most reliably when creating PNG diagrams.

# Sample Diagrams
## based on unedited PlantUML model
![Unedited Model](https://github.com/donbr/developerWorks/blob/master/out/iot-coldchain-network/composer/composer.png)

## based on customized PlantUML model

![Blockchain Network - Part 1](https://github.com/donbr/developerWorks/blob/master/out/iot-coldchain-network/model/composer%20page%201.png)

![Blockchain Network - Part 2](https://github.com/donbr/developerWorks/blob/master/out/iot-coldchain-network/model/composer%20page%202.png)