This abstract class is used to automatically make HTTP requests. 

The Helper is constructed with two parameters : 
* the Context : the Activity making the request,
* a RESTListener : the class which reacts asynchronously and gives the result to the Context. This class is defined anonymously and must override the methods declared in the corresponding interface, which means at least one method when everything is okay and one method when an error occurs.

When making a request, you need to provide two parameters : 
* the uri (the server url is already known),
* the type of the element you want to make the request upon.

You need to know if your request will return a single result or a list of results, because you will use either SingleResultRESTHelper or MultipleResultsRESTHelper with the appropriate listener.

Here is an example of GET request for a list of treatments : 

    RESTHelper<Treatment> restHelper = new MultipleResultsRESTHelper<Treatment>(this, new MultipleResultsRESTListener<Treatment>() {
        @Override
        public void onGetResponse(List<Treatment> results) {
            // code executed when results are received
            // access for the calling activity can be done with ExampleActivity.this
        }
        @Override
        public void onError() {
           // code executed when there is an error during the HTTP request or parsing
        }
    }

It's the same for a SingleResultRESTHelper, with the SingleResultRESTListener.