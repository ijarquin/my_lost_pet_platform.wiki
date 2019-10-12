### **Design and Behaviour**

PetsScraper is an application designed to retreive pets from the two main websites pets rescues center in gran canaria. The application will fetch the pets from this two centers, it will create a create a checksum for each of the pets and then will generate a json including each pet with each of its checksum. This json will be sent in a request to PetsApi(previously called items_api) so the pets are store in our main db to be retreived later on by PetsClient(previously call my_lost_pet (react application))

### **Architecture**
The app will contain 2 main scrapers
* AlbergueBanaderos
* AlbergueCetaIngenio

Each one of this two scraper will be controlled by its own supervisor so the crash on one of them wont affect the other.

### **Current status**

Under construction