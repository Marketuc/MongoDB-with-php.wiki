### **How to use MongoDB as your database in php**

**## ✅ 1.Install MongoDB (if not already installed)**
[Download MongoDB](https://www.mongodb.com/try/download/community) and follow your OS-specific installation instructions.

Install PHP MongoDB extension
Run this in your terminal:

`pecl install mongodb`

Then add this to your php.ini file:

`extension=mongodb`

Verify it’s installed:

php -m | grep mongodb




**## ✅ 2. Use MongoDB in Plain PHP**
Install Composer library:

composer require mongodb/mongodb

Example PHP code:

`<?php`
`require 'vendor/autoload.php';`

`$client = new MongoDB\Client("mongodb://localhost:27017");`

`$collection = $client->mydb->users;`

`// Insert a document`
`$insertResult = $collection->insertOne([`
    `'name' => 'John Doe',`
    `'email' => 'john@example.com',`
`]);`

`echo "Inserted with Object ID '{$insertResult->getInsertedId()}'";`

`// Query`
`$result = $collection->find();`

`foreach ($result as $document) {`
    `echo $document['name'], "\n";`
`}`

`?>`

**## ✅ 3. Starting MongoDB Server**
On Windows:
Use the Command Prompt and run:

`"C:\Program Files\MongoDB\Server\6.0\bin\mongod.exe" --dbpath "C:\data\db"`

Or use MongoDB Compass if you prefer GUI.




**## ✅ 4. Basic config.php for MongoDB in PHP**
Create a config.php file like this:


`<?php`
`require 'vendor/autoload.php'; // Ensure Composer autoload is included`

`return [`
    `'mongodb' => [`
        `'host'     => 'localhost',`
        `'port'     => 27017,`
        `'database' => 'mydatabase',`
        `'username' => '',  // Leave blank if not using auth`
        `'password' => '',  // Leave blank if not using auth`
    `]`
`];`
`?>`

**## ✅ 5. Connecting Using the Config File**
In your main file (e.g., index.php):

``<?php``
``require 'vendor/autoload.php';``

``$config = require 'config.php';``

``$mongoUri = "mongodb://{$config['mongodb']['host']}:{$config['mongodb']['port']}";``

``$client = new MongoDB\Client($mongoUri);``

``$db = $client->{$config['mongodb']['database']};``

``// Example usage``
``$collection = $db->users;``
``$result = $collection->find();``

``foreach ($result as $doc) {``
    ``echo $doc['name'] ?? 'No name', "<br>";``
``}``
``?>``