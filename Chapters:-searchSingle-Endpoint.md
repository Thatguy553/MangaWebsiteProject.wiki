```php
include_once __DIR__ . '/../../config/database.php';
include_once __DIR__ . '/../../class/chapters.php';

$db = new Database();
$conn = $db->connect();

$items = new Chapters($conn);
$items->ChNum = isset($_GET['chnum']) ? $_GET['chnum'] : die();
$items->Series = isset($_GET['series']) ? $_GET['series'] : die();
$items->searchSingle();

if ($items->Title != null) {
    // Create Array
    $emp_arr = array(
        "UID" => $items->UID,
        "ChNum" => $items->ChNum,
        "Series" => $items->Series,
        "Title" => $items->Title,
        "Pages" => $items->Pages,
        "Folder" => $items->Folder,
        "SeriesFolder" => $items->ExistingFolder);

    http_response_code(200);
    echo json_encode($emp_arr);
} else {
    http_response_code(204);
    print_r("Series not found.");
}
```

This endpoint is rather similar to the [search](https://github.com/Thatguy553/MangaWebsiteProject/wiki/Chapters:-Search-Endpoint) endpoint, The only major difference is that it now accepts a chapter number (ChNum).

This function is used in **views/JS/series.js** in the function **chapterPage()** to grab some required information to help another function load the chapter pages for the user to view.

The URL for this endpoint should look something similar to https://domain.com/api/chapters/searchSingle.php?series=55&chnum=1.

The resulting JSON should be a single chapter, and look like the following, it will be different from the above search endpoint since it only needs to contain a single chapter.

```{"UID":"8","ChNum":"1","Series":"55","Title":"Series 2","Pages":"0","Folder":"chapter_5fcc03790d622","SeriesFolder":"series_5fc5cc3f19686"}```