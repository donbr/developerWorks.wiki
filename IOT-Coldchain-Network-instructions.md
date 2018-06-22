# Reference
 * [Hyperledger Composer Basics](https://www.ibm.com/developerworks/cloud/library/cl-model-test-your-blockchain-network-with-hyperledger-composer-playground/index.html) tutorial
 * good overview of:
   * permissions
   * creating blockchain events in a supply chain scenario (but not consuming them)
   * using testing tools to validate blockchain logic and permissions

# Destroy and recreate blockchain environment

## stop Hyperledger Fabric, cleanup Docker containers, and remove PeerAdmin card
```bash
cd ~/fabric-tools
./stopFabric.sh
./teardownFabric.sh

```

## destroy old Docker containers and images
```bash
docker stop $(docker ps -aq)
docker rm $(docker ps -aq)
docker rmi $(docker images dev-* -q)

```

## remove connection profiles and cards
```bash
rm -rf ~/.composer
rm -rf ~/.composer-connection-profiles/hlfv1
rm -f ~/.composer-credentials/*

```

## start Hyperledger Fabric and create PeerAdmin card
```bash
cd ~/fabric-tools
./startFabric.sh
./createPeerAdminCard.sh

```

## start Playground web app

composer-playground

# IOT network and rest server setup
```bash
cd ~
mv HyperledgerComposer "HyperledgerComposer-$(date +"%Y-%m-%d %H-%M-%S")"
mkdir HyperledgerComposer && cd HyperledgerComposer
git clone https://github.com/makotogo/developerWorks.git

cd ~/HyperledgerComposer/developerWorks/iot-perishable-network-advanced
npm install

composer network install -c PeerAdmin@hlfv1 -a dist/iot-perishable-network-advanced.bna@0.1.13

composer network start --networkName iot-perishable-network-advanced --networkVersion 0.1.13 -A admin -S adminpw -c PeerAdmin@hlfv1

composer card import -f admin@iot-perishable-network-advanced.card

composer-rest-server -c admin@iot-perishable-network-advanced  -n always -w true

```

 * TO DO:  Test [multi-user](https://ibm-blockchain.github.io/develop/integrating/enabling-multiuser) mode for the REST server

# Setup Participants and Assets
```bash
curl -X POST --header 'Content-Type: application/json' --header 'Accept: application/json' -d '{}' 'http://localhost:3000/api/org.acme.shipping.perishable.SetupDemo'

```

# Create identities in new terminal window
```bash
cd ~/HyperledgerComposer/developerWorks/iot-perishable-network-advanced

composer identity issue -c admin@iot-perishable-network-advanced  -f grower1.card -u grower1 -a 'resource:org.acme.shipping.perishable.Grower#farmer@email.com'
composer card import -f grower1.card 

composer identity issue -c admin@iot-perishable-network-advanced  -f shipper1.card -u shipper1 -a 'resource:org.acme.shipping.perishable.Shipper#shipper@email.com'
composer card import -f shipper1.card

composer identity issue -c admin@iot-perishable-network-advanced  -f importer1.card -u importer1 -a 'resource:org.acme.shipping.perishable.Importer#supermarket@email.com'
composer card import -f importer1.card

composer identity issue -c admin@iot-perishable-network-advanced  -f sensor_temp1.card -u sensor_temp1 -a 'resource:org.acme.shipping.perishable.TemperatureSensor#SENSOR_TEMP001'
composer card import -f sensor_temp1.card

composer identity issue -c admin@iot-perishable-network-advanced  -f sensor_gps1.card -u sensor_gps1 -a 'resource:org.acme.shipping.perishable.GpsSensor#SENSOR_GPS001'
composer card import -f sensor_gps1.card

```

# Create Angular UI for assets
 * not part of original tutorial
```bash
cd ~/HyperledgerComposer/developerWorks/iot-perishable-network-advanced
yo hyperledger-composer:angular

```

## input to Yeoman generator
```bash
**Welcome to the Hyperledger Composer Angular project generator**
? Do you want to connect to a running Business Network? Yes
? Project name: iot-perishable-app
? Description: Hyperledger Composer Angular project
? Author name: Don Branson
? Author email: don.branson@ibm.com
? License: Apache-2.0
? Name of the Business Network card: admin@iot-perishable-network-advanced 
? Do you want to generate a new REST API or connect to an existing REST API?  Connect to an existing REST API
? REST server address: http://localhost
? REST server port: 3000
? Should namespaces be used in the generated REST API? Namespaces are used
```

## Start Angular UI

```bash
cd iot-perishable-app
npm start

```

# enable web socket functionality

install command line web socket client
```bash
npm install -g wscat

```

start web socket client - and leave running
```bash
wscat -c ws://localhost:3000
```
NOTE:  press CTRL+C to quit

# submit sample transactions
```bash
composer transaction submit --card grower1@iot-perishable-network-advanced -d '{"$class": "org.acme.shipping.perishable.ShipmentPacked", "shipment": "resource:org.acme.shipping.perishable.Shipment#SHIP_001"}'

composer transaction submit --card shipper1@iot-perishable-network-advanced -d '{"$class": "org.acme.shipping.perishable.ShipmentPickup", "shipment": "resource:org.acme.shipping.perishable.Shipment#SHIP_001"}'

composer transaction submit --card shipper1@iot-perishable-network-advanced -d '{"$class": "org.acme.shipping.perishable.ShipmentLoaded", "shipment": "resource:org.acme.shipping.perishable.Shipment#SHIP_001"}'

composer transaction submit --card sensor_temp1@iot-perishable-network-advanced -d '{ "$class": "org.acme.shipping.perishable.TemperatureReading", "centigrade": 2, "shipment": "resource:org.acme.shipping.perishable.Shipment#SHIP_001"}'

composer transaction submit --card sensor_temp1@iot-perishable-network-advanced -d '{ "$class": "org.acme.shipping.perishable.TemperatureReading", "centigrade": 3, "shipment": "resource:org.acme.shipping.perishable.Shipment#SHIP_001"}'

composer transaction submit --card sensor_temp1@iot-perishable-network-advanced -d '{ "$class": "org.acme.shipping.perishable.TemperatureReading", "centigrade": 11, "shipment": "resource:org.acme.shipping.perishable.Shipment#SHIP_001"}'

composer transaction submit --card sensor_gps1@iot-perishable-network-advanced -d '{"$class": "org.acme.shipping.perishable.GpsReading", "readingTime": "2200", "readingDate": "20171118", "latitude": "40.6840", "latitudeDir": "N", "longitude": "74.0062", "longitudeDir": "W", "shipment": "resource:org.acme.shipping.perishable.Shipment#SHIP_001"}' 

composer transaction submit --card importer1@iot-perishable-network-advanced -d '{"$class": "org.acme.shipping.perishable.ShipmentReceived", "shipment": "resource:org.acme.shipping.perishable.Shipment#SHIP_001"}'

```