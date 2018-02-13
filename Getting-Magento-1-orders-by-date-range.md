```
$connector = ConnectorFactory::build(
    'MagentoV1', 'http://www.kissmetic.com',
                CredentialsFactory::build('MagentoV1')
                            ->setUsername('kissmetic')
                            ->setPassword('aWJMmjpH4e9V8FurH8ax')
            );
```