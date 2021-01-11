```php
$header = getallheaders(); # Restricts access to the API should the api-key be missing.
if (!$header['api-key']) {
    print_r(["ERROR" => "ACCESS DENIED"]);
    exit;
}

include_once __DIR__ . '/../../config/database.php';
include_once __DIR__ . '/../../class/chapters.php';

$db = new Database();
$conn = $db->connect();
$items = new Chapters($conn);

$items->Title = $_POST['title'];
$items->ChNum = $_POST['chnum'];
$items->Series = $_POST['series'];
$items->Rar = $_FILES['files'];
$items->ExistingFolder = $_POST['folder'];

if ($_SERVER['REQUEST_METHOD'] === 'POST') {
    if (isset($_FILES['files'])) {
        $errors = [];
        $extensions = ['zip', 'rar', '7z'];

        $file_name = $_FILES['files']['name'][0];
        $file_tmp = $_FILES['files']['tmp_name'][0];
        $file_type = $_FILES['files']['type'][0];
        $file_size = $_FILES['files']['size'][0];
        $file_ext = strtolower(end(explode('.', $file_name)));

        if (!in_array($file_ext, $extensions)) {
            $errors[] = 'Extension not allowed: ' . $file_name . ' ' . $file_type;
        }

        if ($file_size > 100000000) {
            $errors[] = 'File size exceeds limit: ' . $file_name . ' ' . $file_type;
        }

        // Moves file to folder
        if (empty($errors)) {
            $items->Image = $_FILES['files'];
            if ($items->insert()) {
                print_r("Series Successfully Created");
            } else {
                print_r("Series Could not be Created");
            }
        }

        if ($errors) {
            print_r($errors);
        }

    }
}
```

This endpoint handles the creation of chapters. Currently it takes the Chapter **Title**, **Number**, the linked **Series**, and the **Zip** file as well as the series **Folder**. 

The only checks currently done in the endpoint are to make sure the it has the correct extension, and isnt above the set size limit.

Note: After extraction the zip file is immediately deleted.