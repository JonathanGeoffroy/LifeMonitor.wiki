The RESTHelper abstract class is used to automatically make HTTP requests. 

The RESTHelper is constructed with a parameter Context : the Activity making the request.

When making a request, you need to provide two parameters : 
* the uri (the server url is already known),
* the type of the element you want to make the request upon.
* a RESTListener : the class which reacts asynchronously and gives the result to the Context. This class is defined anonymously and must override the methods declared in the corresponding interface, which means at least one method when everything is okay and one method when an error occurs.

You need to know if your request will return a single result or a list of results, because you will use either SingleResultRESTListener or MultipleResultsRESListener with the RESTHelper.

Here is an example of GET request for a list of treatments : 

    RESTHelper<Treatment> restHelper = new RESTHelper<Treatment>(this);
    restHelper.sendGETRequestForSingleResult("/treatment", Treatment.class,
      new MultipleResultsRESTListener<Treatment>() {
        @Override
        public void onGetResponse(List<Treatment> results) {
            // code executed when the request succeeds
            // to access the Activity requesting, for example MyActivity, use MyActivity.this
        }

        @Override
        public void onError() {
            // code executed when there's a problem with the request
        }
    });

It's quite the same use for a single result GET request.