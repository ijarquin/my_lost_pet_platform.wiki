### **Design and Behaviour**

MyLostPetPlatform is an umbrella app application that contains a few other applications with the purpose to serve as a single point of reference for all the pet lost in Canary Island(In the future the functionality will be extended to national and international territories).

The platform will allow users to upload information about missing pets or pets that are currently looking for a new home. The application will also scrape the two main animal rescue websites in Gran Canaria so we can show information about those animals that are also looking for a new home.

The idea is that you can visualise all the pets from the main rescue centres on Gran Canaria as well as other pets introduces by anonymous users. You will also be able to contact user to request information about the pets through the app.

### **Architecture**
MyLostPetPlatform architecture is split into a few different apps, each one with its own single purpose. Each application will run under their own Supervisors structure, so issues or crashes in one doesnt necesarily affect others. Bellow you can see a very base view of the architecture itself.

[MyLostPetPlatform](https://github.com/isaacjarquin/my_lost_pet_platform/wiki/MyLostPetPlatform)
  
    -->  [PetsApi](https://github.com/isaacjarquin/my_lost_pet_platform/wiki/PetsApi)
  
    -->  [PetsScrapper](https://github.com/isaacjarquin/my_lost_pet_platform/wiki/PetsScrapper)
  
    -->  [PetsClient](https://github.com/isaacjarquin/my_lost_pet_platform/wiki/PetsClient)
  
    -->  [PetsMailer](https://github.com/isaacjarquin/my_lost_pet_platform/wiki/PetsMailer)

### **Current status**

Under construction
