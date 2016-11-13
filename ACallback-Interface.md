# ACallback Interface

This method is meant to be a minimalistic interpretation of the Observer pattern. Due to it's minimalism, this interface will only work when a view needs to interact with the state of a single controller.

# Implementation

To implement this pattern, there are four steps that must be taken. First you controller that saves and manages the state
needs to have a constructor that takes in a reference to the view that called it. Second, the controller must call that view .update() function any time state in the controller changes.

    public class RequestController {
        private ArrayList<Request> requests;
        private ACallback cbInterface;

        public RequestController(ACallback cbInterface){
            this.cbInterface = cbInterface;
            this.requests = new ArrayList<>();
        }

        public void add(Request request){
            requests.add(request);
            cbInterface.callback();
        }

       /**
       * This function searches for all requests made by a user
       * @param userID
       */
       public void getUserRequest(final UUID userID) {
            // Get all user requests from the database
            AsyncController controller = new AsyncController();
            JsonArray queryResults = controller.getAllFromIndexFiltered("request", "rider", userID.toString());
            for (JsonElement result : queryResults) {
                try {
                    requests.add(new Request(result.getAsJsonObject().getAsJsonObject("_source")));
                } catch (Exception e) {
                    Log.i("Error parsing requests", e.toString());
                }
            }
            cbInterface.callback();
        }


 Third, you're view must pass in a reference to itself when it creates the controller. Finally, it must implement a  public callback() function that decides to do with the knowledge that state has changed for the model.

    public class GeoView extends FragmentActivity implements  ACallback, OnMapReadyCallback, ConnectionCallbacks, OnConnectionFailedListener, {
    private RequestController requests;
    ...

    onCreate(){
    requests = new RequestController(this);
    ...
    }
    ...

    public void callback(){
        if(requests.size() > 0 ){;
            addMarkers(requests.getList());
        };
    }