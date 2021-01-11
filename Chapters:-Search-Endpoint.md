```php
include_once __DIR__ . '/../../config/database.php';
include_once __DIR__ . '/../../class/chapters.php';

$db = new Database();
$conn = $db->connect();

$items = new Chapters($conn);
$items->UID = isset($_GET['series']) ? $_GET['series'] : die();
$stmt = $items->searchList();
$itemCount = $stmt->rowCount();

if ($itemCount > 0) {
    $seriesArr = array();
    $seriesArr["body"] = array();
    $seriesArr["itemCount"] = $itemCount;

    while ($row = $stmt->fetch(PDO::FETCH_ASSOC)) {
        extract($row);
        $e = array(
            "UID" => $UID,
            "ChNum" => $ChNum,
            "Series" => $series,
            "Title" => $Title,
            "Pages" => $Pages,
            "Folder" => $Folder);

        array_push($seriesArr["body"], $e);
    }
    echo json_encode($seriesArr);
} else {
    http_response_code(204);
    print_r(array("message" => "No series found"));
}
```

This Endpoint takes GET variables (URL Variables) and uses them to search through the database for chapters from a certain series and ECHOs them as JSON.

Currently this endpoint is only used in **Views/JS/series.js** in the function **seriesPage()**.

The URL would look something like http://domain.com/api/chapters/search.php?series=55.


The JSON will look something like this, but with your own data if there is any.

```json
{"body":[{"UID":"8","ChNum":"1","Series":"55","Title":"Series 2","Pages":"0","Folder":"chapter_5fcc03790d622"},{"UID":"10","ChNum":"2","Series":"55","Title":"Pages Test","Pages":"9","Folder":"chapter_5fcc073598848"}],"itemCount":2}
```

"body" is the container for each chapter in that series, "itemCount" is the total chapters.  The rest is self explanatory.