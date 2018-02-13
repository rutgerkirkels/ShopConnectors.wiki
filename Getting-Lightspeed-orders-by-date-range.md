Access to the Lightspeed API is granted by a key and a password.

```
<?php
use \rutgerkirkels\ShopConnectors\Entities\Credentials\CredentialsFactory;
use \rutgerkirkels\ShopConnectors\Connectors\ConnectorFactory;
use \rutgerkirkels\ShopConnectors\Models\DateRange;

// Build the credentials object
$credentials = CredentialsFactory::build('Lightspeed')
    ->setKey('d779b966f54080abc9932a18c876cd85')
    ->setPassword('c226a8ddbcf2fb915e3f9f39c58ef2ed');

// Build the connector object 
$connector = ConnectorFactory::build(
    'Lightspeed', '<api_host>', $credentials
);

// Determine the date range
$dateRange = new DateRange(new DateTime('2018-01-01'), new DateTime('2018-01-02'));

// Retrieve the orders
$orders = $connector->getOrdersByOrderDate($dateRange);

?>
```