When making a call to [All Standard Fields](http://sparkplatform.com/docs/api_services/standard_fields#all_standard_fields) or [All Custom Fields](http://sparkplatform.com/docs/api_services/custom_fields#Service-custom_fields) service, you can retrieve the LastUpdated field along with it to know when it was last modified

     $api->last_updated

# Example

     $result = $api->StandardFields();
     echo("Last updated: " . $api->last_updated . "\n");

