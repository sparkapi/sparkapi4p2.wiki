Applications that wish to integrate the Spark Bar in their application must use an [OpenID/OAuth 2 key](http://sparkplatform.com/docs/authentication/openid_oauth2_authentication).  [Spark API Auth](http://sparkplatform.com/docs/authentication/spark_api_authentication) keys will **not** be compatible with the Spark Bar.

See also [Hybrid Authentication](https://github.com/sparkapi/sparkapi4p2/wiki/Hybrid-Authentication), which is a prerequisite to obtaining your OAuth 2 access token.

# Example
     # First, you must obtain an OAuth 2 access token, which we'll assume is 
     # referenced by the variable $access_token.
     $spark_bar_token = $api->GetSparkBarToken($access_token);
     if ($spark_bar_token == false) {
          echo "API Error Message: {$api->last_error_mess}<br>\n";
          exit;
     }
     else {
       # $spark_bar_token will store the Spark Bar Token, which you'll pass to the
       # Javascript interface documented at the link below.
     }

# Spark Platform Documentation
[Spark Bar Integration](http://sparkplatform.com/docs/supporting_documentation/spark_bar_integration)