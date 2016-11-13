# Important Notes
All asynchronous tasks should be done from the AsyncController class. Please ask Mack or Justin if you need help adding new queries to the AsyncDatabaseController or AsyncController

# Examples of different ways to use Async controller and how to build returned items


                Vehicle vehicle = new Vehicle(1994, "chevy", "truck");

                Driver driver = new Driver("James", new Date(), "123", "thing1@email.com", "8675319", vehicle, "123");

                System.out.println(new AsyncController().create("user", driver.getID().toString(), new Gson().toJson(driver)));

                System.out.println(new AsyncController().getAllFromIndexFiltered("user", "id", "AAAAAAAAAAAAAAAAAAAAAAAAAAA"));

                System.out.println(new AsyncController().getAllFromIndex("user"));

                User driver2 = new Gson().fromJson(new AsyncController().get("user", "id", driver.getID().toString()), User.class);

                System.out.println(driver.equals(driver));

                System.out.println(driver2.getID());

# AsyncController().Create 
This method will be used to create an instance of a class to be stored in the elasticsearch database, assuming that the class is tracked by us in elasticsearch. The syntax for usage is as follows:
                

                AsyncController().create(String className, String instanceUUID, Json classInstance);
Note: Json classInstance is typically defined as Gson().toJson(classInstance))

This method can also be used to update the existing data. An example is as follows:

        AsyncController con = new AsyncController();
        String driverId = "somePreExistingId";
        Driver driver = new Gson().fromJson(con.get("user", "id", driverId), Driver.class);
        driver.setName("newName");
        con.create("user", driver.getID().toString(), new Gson().toJson(driver));


# AsyncController().getAllFromIndexFiltered
This method will be used to query an index for all entries containing a matching value for a specified variable, assuming that the class and variable exist in elastic search. The syntax for usage is as follows:


                AsyncController().getAllFromIndexFiltered(String className, String indexVariable,String variableSearchedFor)
Note: This function returns a JsonArray

# AsyncController().getAllFromIndex
This method will be used to query an index for all entries contained in the specified index. The syntax for usage is as follows:


                AsyncController().getAllFromIndex(String indexName);
Note: This function returns a single JsonArray

# AsyncController().get
This method will return the first instance of a class with a matching variable, typically UUID will be used
    

               AsyncController().get(String dataClass, String attribute, String value);
Note: className.class is used by the Gson().fromJson() method, and is the second argument after AsyncController.get()

# Creating a class from an AsyncController Call
To create a class using one of the above AsnycController methods, the following pattern should be followed, where


               //To create a single object; for JsonArrays just iterate through the array and call
               // the same new Gson().fromJson() on each Json
               ClassName c = new Gson().fromJson(new AsyncController().get(String dataClass, String attribute, String value), Class c);