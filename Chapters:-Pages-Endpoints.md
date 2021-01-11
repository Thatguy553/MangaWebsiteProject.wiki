**"Rough Explanation"**
```php
include_once __DIR__ . '/../../config/database.php';
include_once __DIR__ . '/../../class/chapters.php';

$db = new Database();
$conn = $db->connect();

$items = new Chapters($conn);
$items->Folder = $_POST['cfolder'];
$items->ExistingFolder = $_POST['sfolder'];
$pages = $items->pageArr();
if (count($pages) > 0) {
    $pagesArr = array();
    $pagesArr["body"] = array();
    $pageNum = count($pages);

    $i = 0;
    while ($pageNum > 0) {
        extract($pages);
        $e = array(
            "Page" => $pages[$i],
        );

        array_push($pagesArr["body"], $e);
        $pageNum = $pageNum - 1;
        $i = $i + 1;
    }
    echo json_encode($pagesArr);
} else {
    http_response_code(204);
    print_r(array("message" => "No series found"));
}
```

The pages endpoint is necessary for the readers to actually see pages for each chapter. (This file can be found in **Views>JS**.)
What it is doing is taking POST data sent from the **series.js** file, in the **PageArr()** function and sending that to the chapters class function **pageArr**.

The chapter class takes this information and runs a **scandir()** using a path made with the received information. The function then pushes the **scandir()** array, along with the Chapter and Series folder into one array and returns this array.

The pages endpoint takes this array, extracts it, turns it into an associative array, and then echo's the new associative array as JSON for the client side to receive, parse, and display for the reader.