How to use MongoDB as your database in php

Install MongoDB (if not already installed)
[Download MongoDB](https://www.mongodb.com/try/download/community) and follow your OS-specific installation instructions.

Install PHP MongoDB extension
Run this in your terminal:

pecl install mongodb

Then add this to your php.ini file:

extension=mongodb

Verify it’s installed:

php -m | grep mongodb



***
✅ 2. Use MongoDB in Plain PHP
Install Composer library:

composer require mongodb/mongodb

Example PHP code:
<?php
require 'vendor/autoload.php';

$client = new MongoDB\Client("mongodb://localhost:27017");

$collection = $client->mydb->users;

// Insert a document
$insertResult = $collection->insertOne([
    'name' => 'John Doe',
    'email' => 'john@example.com',
]);

echo "Inserted with Object ID '{$insertResult->getInsertedId()}'";

// Query
$result = $collection->find();

foreach ($result as $document) {
    echo $document['name'], "\n";
}