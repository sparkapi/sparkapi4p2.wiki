When making various calls in the PHP API Client, you may want to check for any error codes that may come up (due to various handling issues).  The documented Error Codes are available [here](http://alpha.sparkplatform.com/docs/supporting_documentation/error_codes).

# Example
     $resultscheck = $api->GetListings();
     if ($resultcheck === false) {
          echo "API Error Code: {$api->last_error_code}<br>\n";
          echo "API Error Message: {$api->last_error_mess}<br>\n";
          exit;
     } else {
          // enter outcome here if successful call (for example print_r($resultscheck);)
     }

# Spark Platform Documentation
[Spark Platform Error Codes](http://alpha.sparkplatform.com/docs/supporting_documentation/error_codes)