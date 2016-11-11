# Examples of different ways to use Async controller and how to build returned items


                Vehicle vehicle = new Vehicle(1994, "chevy", "truck");

                Driver driver = new Driver("James", new Date(), "123", "thing1@email.com", "8675319", vehicle, "123");

                System.out.println(new AsyncController().create("user", driver.getID().toString(), new Gson().toJson(driver)));

                System.out.println(new AsyncController().getAllFromIndexFiltered("user", "id", "AAAAAAAAAAAAAAAAAAAAAAAAAAA"));

                System.out.println(new AsyncController().getAllFromIndex("user"));

                User driver2 = new Gson().fromJson(new AsyncController().get("user", "id", driver.getID().toString()), Driver.class);

                System.out.println(driver.equals(driver));

                System.out.println(driver2.getID());

# AsyncController().Create 
This method will be used to create an instance of a class to be stored in the elasticsearch database, assuming that the class is tracked by us in elasticsearch. The syntax for usage is as follows:
                

                AsyncController().create(String className, String instanceUUID, Json classInstance);
Note: Json classInstance is typically defined as Gson().toJson(classInstance))

# AsyncController().getAllFromIndexFiltered
This method will be used to query an index for all entries containing a matching value for a specified variable, assuming that the class and variable exist in elastic search. The syntax for usage is as follows:


                AsyncController().getAllFromIndexFiltered(String className, String indexVariable,String variableSearchedFor)
