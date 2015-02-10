The RESTHelper abstract class is used to automatically make HTTP requests. 

The RESTHelper is constructed with a parameter Context : the Activity making the request.

## GET request

When making a GET request, you need to provide three parameters : 
* the uri (the server url is already known),
* the type of the element you want to make the request upon,
* a RESTListener : the class which reacts asynchronously and gives the result to the Context. This class is defined anonymously and must override the methods declared in the corresponding interface, which means at least one method when everything is okay and one method when an error occurs.

You need to know if your request will return a single result or a list of results, because you will use either SingleResultRESTListener or MultipleResultsRESListener with the RESTHelper.

### Example

Here is an example of GET request for a list of treatments : 

    RESTHelper<Treatment> restHelper = new RESTHelper<Treatment>(this);
    restHelper.sendGETRequestForMultipleResults("/treatments", Treatment.class,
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

## POST request

When making a POST request, you need to provide four parameters : 
* the object you want to add on REST service,
* the uri (the server url is already known),
* the type of the element you want to make the request upon,
* a PostListener : the class which reacts asynchronously and gives the result to the Context. This class is defined anonymously and must override the methods declared in the corresponding interface, which means at least one method when everything is okay and one method when an error occurs.

The REST service will send you back the object you just added in case of success, else you will get an error.

### Example

Here is an example of POST request for adding a treatment:

    RESTHelper<Treatment> restHelper = new RESTHelper<Treatment>(getContext());
    Treatment t = ...
    restHelper.sendPOSTRequest(t, "/treatments/", Treatment.class, new PostListener<Treatment>() {
        @Override
        public void onSuccess(Treatment addedObject) {
            // Processing added object
        }

        @Override
        public void onError() {
            // Processing error
        }
    });

## Other Requests

It's also possible to make a simple request to a given URL, for example to use online WebServices. You just need to provide:
* the url of the WebService
* a SingleResultRESTListener : the class which reacts asynchronously and gives the result to the Context. This class is defined anonymously and must override the methods declared in the corresponding interface, which means at least one method when everything is okay and one method when an error occurs. The returned type is always a String.

### Example

Here is an example to access a Google WebService:

    this.restHelper.makeRequest(requestUrl.toString(), new SingleResultRESTListener<String>() {
        @Override
        public void onGetResponse(String result) {
            // Processing the String result
        }
        @Override
        public void onError() {
            // Processing error
        }
    });