With the newest release of the API, you can now authenticate using 'OpenId' and 'OAuth2' method (opposed to just the 'OAuth2' alone method).  This page goes over the new [Hybrid Authentication](http://alpha.sparkplatform.com/docs/authentication/openid_oauth2_authentication):

# Example
     // Sets the OpenId/OAuth2 Hybrid Authentication
     $api = new SparkAPI_Hybrid($client_id, $client_secret, $application_callback_uri);
     
     // This is similar to our OAuth2 only authentication call.  The interface for each client is identical.
     // To build the URI to redirect the end user to, invoke the "authentication_endpoint_uri" method, e.g.:
     header("Location: " . $api->authentication_endpoint_uri());
     
     // After this "code" is retrieved and you are redirected back, you will need to issue a Grant request with the "code" value brought back.

     $result = $api->Grant($code_value);

# Spark Platform Documentation
[OpenID + OAuth 2 Hybrid Protocol](http://alpha.sparkplatform.com/docs/authentication/openid_oauth2_authentication)