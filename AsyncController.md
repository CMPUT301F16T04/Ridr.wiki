Examples of different ways to use Async controller and how to build returned items

                Vehicle vehicle = new Vehicle(1994, "chevy", "truck");

                Driver driver = new Driver("James", new Date(), "123", "thing1@email.com", "8675319", vehicle, "123");

                System.out.println(new AsyncController().create("user", driver.getID().toString(), new Gson().toJson(driver)));

                System.out.println(new AsyncController().getAllFromIndexFiltered("user", "id", "AAAAAAAAAAAAAAAAAAAAAAAAAAA"));

                System.out.println(new AsyncController().getAllFromIndex("user"));

                User driver2 = new Gson().fromJson(new AsyncController().get("user", "id", driver.getID().toString()), Driver.class);

                System.out.println(driver.equals(driver));

                System.out.println(driver2.getID());