```php
$header = getallheaders(); # Restricts access to the API should the api-key be missing.
if (!$header['api-key']) {
    print_r(["ERROR" => "ACCESS DENIED"]);
    exit;
}

// DB and Series class include
include_once __DIR__ . '/../../config/database.php';
include_once __DIR__ . '/../../class/chapters.php';

// Class Initialization
$db = new Database();
$conn = $db->connect();
$items = new Chapters($conn);

// Variables Assigned for series class via POST
$items->UID = $_POST['uid'];
$items->ChNum = $_POST['chnum'];
$items->Title = $_POST['title'];

if ($items->update()) {
    print_r("Series data updated.");
} else {
    print_r("Series data could not be updated.");
}
```

This endpoint is rather simple, it takes post data and sends it to the chapter class to be sanitized and uploaded to the database for the chapter that matches the UID.

For chapters currently I only allow for changing the Title and Chapter number, I dont currently plan to allow staff/admins update pages because if your going that far might as well just delete the chapter and upload a new one. I can think of a few reasons you might want to just update the pages but I currently dont feel like re-writing the update functions to allow re-uploading.

Class functions will be explained later, a link will be provided in each API endpoint once I get to it.