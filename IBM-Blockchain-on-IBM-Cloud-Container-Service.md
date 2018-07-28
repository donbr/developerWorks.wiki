# Reference
* [IBM Blockchain Prepare & Setup guide](https://ibm-blockchain.github.io/setup/)

NOTE:  If you encounter an error message similar to the following running the Kubernetes creation script please refer to my [workaround documented on GitHub](https://github.com/IBM-Blockchain/ibm-container-service/issues/107)

```bash
Waiting for joinchannel container to be Completed
```

# Required CLIs and plugins
1. Hyperledger Composer CLI
```bash
npm install -g composer-cli
```

2. Download and install [Kubernetes kubectl CLI](https://kubernetes.io/docs/tasks/kubectl/install/)
* validation:  `kubectl version`

3. Download and install the [IBM Cloud CLI](https://console.bluemix.net/docs/cli/reference/bluemix_cli/download_cli.html#download_install)
* validation:  `bx -v`

4. Add the Container Service repo and Container Service plugin

```bash
bx plugin repo-add bluemix https://plugins.ng.bluemix.net
bx plugin install container-service -r bluemix
```

# setup a container cluster

1. login to IBM Cloud using CLI
```bash
bx api api.ng.bluemix.net
bx login --apikey @~/apiKey.json
bx target -o branson-ibm -s dev
```

2. create a cluster on the IBM Container Service
```bash
bx cs cluster-create --name blockchain
```
NOTE:  to remove an existing cluster
```bash
bx cs cluster-rm blockchain
```

3. monitor progress of cluster creation
```bash
bx cs clusters
```
 * once the _State_ shows _normal_, it's ready for use
 * may take up to 30 minutes

4. validate status of Kubernetes workers
```bash
bx cs workers blockchain
```
 * record the public IP address, as it is required later in the setup process

# Kubernetes configuration to use Container Service cluster
1. obtain required **export** parameter form Bluemix
```bash
bx cs cluster-config blockchain
```
2. cut and paste **export** string to terminal window

3. run Kubernetes kubectl command to validate setup
```bash
kubectl get pods -a
```
NOTE:  This is just to confirm the connection to the container.  At this point you should see 'No Resources found'.

# Install the Blockchain network
1. clone ibm-container-service repository
```bash
cd ~
mv ContainerService "ContainerService-$(date +"%Y-%m-%d %H-%M-%S")"
mkdir ContainerService && cd ContainerService
git clone https://github.com/IBM-Blockchain/ibm-container-service
```

2. run Kubernetes cleanup and installation scripts
```bash
cd ~/ContainerService/ibm-container-service/cs-offerings/scripts
./delete_all.sh -i
./create_all.sh --with-couchdb
```

3. run **kubectl proxy** to review results
```bash
kubectl proxy
```
 * open [kubectl browser application](http://localhost:8001/ui)


# Set up Composer Playground
1. Launch the Playground
 * http://_public Kubernetes IP_:31080
2. Deploy your BNA file using the *hlfv1* connection
 * **network admin card** name:  admin@<**Business Network** name>
 * use ID and Secret as credentials
   * Enrollment ID:  admin
   * Enrollment Secret:  adminpw

# Create and start the REST server
```bash
cd ~/ContainerService/ibm-container-service/cs-offerings/scripts
./create/create_composer-rest-server.sh --business-network-card <network admin card>
```

# OTHER INFORMATION

## To update a server *Composer Card* with the public IP of the cluster

1. Download the admin card from Hyperledger Composer playground

2. Run the following script to update the admin card to use the public IP address
```bash
cd ~/ContainerService/ibm-container-service/cs-offerings/scripts/
./connection-profile/update_card.sh -c ~/Downloads/admin.card -a <public IP address>
```