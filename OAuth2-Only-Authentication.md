One of the options to authenticate with is using 'OAuth2' alone method.  This page goes over the [OAuth2 Authentication](http://alpha.sparkplatform.com/docs/authentication/oauth2_authentication):

# Example
     // Sets the OAuth2 only Authentication
     $api = new SparkAPI_OAuth($client_id, $client_secret, $application_uri);
     
     // This is similar to our OpenId and OAuth2 Hybrid authentication call.  The interface for each client is identical.
     // To build the URI to redirect the end user to, invoke the "authentication_endpoint_uri" method, e.g.:
     header("Location: " . $api->authentication_endpoint_uri());
     
     // After this "code" is retrieved and you are redirected back, you will need to issue a Grant request with the "code" value brought back.

     $result = $api->Grant($code_value);

# Spark Platform Documentation
[OAuth 2 Only Protocol](http://alpha.sparkplatform.com/docs/authentication/oauth2_authentication)