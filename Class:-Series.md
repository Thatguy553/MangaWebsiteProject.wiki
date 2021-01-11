# Series class methods
The following will be an explanation of each method in the **series** class as well as any other important functions.

### Construct
```php
public function __construct($db)
{
    $this->conn = $db;
    $this->conn->setAttribute(PDO::ATTR_ERRMODE, PDO::ERRMODE_EXCEPTION);
    if (!file_exists(__DIR__ . "/../series")) {
        mkdir(__DIR__ . "/../series");
    }
}
```

The above construct is how the connection to the database configured and used throughout the file. This connection will assigned upon class initialization in the series endpoints.

The if statement makes sure that the necessary directory to store series in exists, and if the directory doesn't exist it creates said directory.

### getSeries
```php
public function getSeries()
{
    $query = "SELECT * FROM " . $this->table . "";
    $stmt = $this->conn->prepare($query);
    $stmt->execute();
    return $stmt;
}
```
This method does as its name suggests, it grabs every existing series from the database and returns an associative array with all the data. Pretty simple no?

### insert
```php
public function insert()
{
    // Variable initialization
    $this->Image = $_FILES['files'];
    $this->Folder = uniqid('series_');

    // Query Stuff
    $query = "INSERT INTO " . $this->table . " SET Title = :title, Description = :desc, Chapters = :chapters, Image = :image, Folder = :folder";
    $stmt = $this->conn->prepare($query);

    // Sanitize
    $this->Title = htmlspecialchars(strip_tags($this->Title));
    $this->Description = htmlspecialchars(strip_tags($this->Description));
    $this->Chapters = htmlspecialchars(strip_tags($this->Chapters));
    $this->Image['name'][0] = htmlspecialchars(strip_tags($this->Image['name'][0]));
    $this->Folder = htmlspecialchars(strip_tags($this->Folder));

    // Bind
    $stmt->bindParam(":title", $this->Title);
    $stmt->bindParam(":desc", $this->Description);
    $stmt->bindParam(":chapters", $this->Chapters);
    $stmt->bindParam(":image", $this->Image['name'][0]);
    $stmt->bindParam(":folder", $this->Folder);

        if (mkdir(__DIR__ . "/../series/" . $this->Folder)) {
        $temp = explode(".", $_FILES["files"]["name"][0]);
        $newfilename = uniqid("img_") . '.' . end($temp);
        if (move_uploaded_file($this->Image['tmp_name'][0], __DIR__ . "/../series/" . $this->Folder . "/" . $newfilename)) {
            if ($stmt->execute()) {
                return true;
            }
        } else {
            rmdir(__DIR__ . "/../series/" . $this->Folder);
        }
    }
    return false;
}
```
This function is a little more complicated than just "inserting" the series into the database, but it also does exactly that.

First off the function sanitizes and then binds the variables that contain the data it needs to avoid SQL injection and XMS attacks.

Next it attempts to make the directory according to the path and randomized folder name, should this step fail the function will just return false.

The function then takes and renames the received image and attempts to move the image to that newly created folder from the last step. Should this fail it will delete the folder created in the last step and make the function return false.

Finally if everything was successful it will attempt to execute the SQL statement created at the top. Currently there is no fall back besides returning false if this fails, in the next commit I make that updates the class files I will add an else to remove both the image and directory should the database execution fail.


### search
```php
public function search()
{
    // DB Query
    $query = "SELECT UID, Title, Description, Chapters, Image, Folder FROM " . $this->table . " WHERE UID = ?";

    // Query prepare, bind, and execute.
    $stmt = $this->conn->prepare($query);
    $stmt->bindParam(1, $this->UID);
    $stmt->execute();

    // Assign query results to variables.
    if ($rows = $stmt->fetch(PDO::FETCH_ASSOC)) {
        $this->UID = $rows['UID'];
        $this->Title = $rows['Title'];
        $this->Description = $rows['Description'];
        $this->Chapters = $rows['Chapters'];
        $this->Image = $rows['Image'];
        $this->Folder = $rows['Folder'];
    }
}
```
This function does as its name states, it takes the UID sent from the endpoint and runs a query through the database to select all rows that have the matching UID.

Should this query be successful every variable will be assigned information returned from the database according to the variable and row. This information can then be used in the endpoint via the following:

```php
$variable = $series($db);
$variable->search($UID);
echo $variable->Title;
```

### Update
```php
public function update()
{
    // Variable initilization
    $this->Image = $_FILES['files'];

    // DB Query and prepare
    $query = "UPDATE " . $this->table . " SET Title = :title, Description = :desc, Chapters = :chapters, Image = :image WHERE UID = :uid";
    $stmt = $this->conn->prepare($query);

    // Image Replace, slight chance of deleting the image and if the function fails to execute, doesnt replace it.
    unlink(__DIR__ . "/../series/" . $this->Folder . "/" . $this->ExistingImage);

    // Sanitization
    $this->UID = htmlspecialchars(strip_tags($this->UID));
    $this->Title = htmlspecialchars(strip_tags($this->Title));
    $this->Description = htmlspecialchars(strip_tags($this->Description));
    $this->Chapters = htmlspecialchars(strip_tags($this->Chapters));
    $this->Image['name'][0] = htmlspecialchars(strip_tags($this->Image['name'][0]));

    // Bind
    $stmt->bindParam(":uid", $this->UID);
    $stmt->bindParam(":title", $this->Title);
    $stmt->bindParam(":desc", $this->Description);
    $stmt->bindParam(":chapters", $this->Chapters);
    $stmt->bindParam(":image", $this->Image['name'][0]);

    // Statement Execution and new image replacement
    if ($stmt->execute()) {
        if (move_uploaded_file($this->Image['tmp_name'][0], __DIR__ . "/../series/" . $this->Folder . "/" . $this->Image['name'][0])) {
            return true;
        }
    }

    return false;
}
```
This function does the same as insert in terms of sanitization and binding, here instead of the SQL being **INSERT INTO**, its **DELETE FROM**. 
There are no fallbacks for a false image update, there will be in the future. 
Currently this function takes the path to the old image using the received folder and image information, and deletes the image if found. 
Next so long as the database execution is a success the new image will be moved to the series folder.

### Delete
```php
public function delete()
    {
        // DB Querys
        $query = "DELETE FROM " . $this->table . " WHERE UID = ?";
        $qFolder = "SELECT * FROM " . $this->table . " WHERE UID = ?";

        // DB Preparation
        $stmt = $this->conn->prepare($query);
        $FolderStmt = $this->conn->prepare($qFolder);

        // Sanitization
        $this->UID = htmlspecialchars(strip_tags($this->UID));

        // Bind
        $stmt->bindParam(1, $this->UID);
        $FolderStmt->bindParam(1, $this->UID);

        // I need to get rid of these nested if stmts
        if ($FolderStmt->execute()) {
            if ($rows = $FolderStmt->fetch(PDO::FETCH_ASSOC)) {
                array_map('unlink', glob(__DIR__ . "/../series/" . $rows['Folder'] . "/*.*"));
                if (file_exists(__DIR__ . "/../series/" . $rows['Folder'])) {
                    if (rmdir(__DIR__ . "/../series/" . $rows['Folder'])) {
                        if ($stmt->execute()) {
                            return true;
                        }
                    }
                } else {
                    if ($stmt->execute()) {
                        return true;
                    }
                }
            } else {
                return false;
            }
        }

        return false;
    }
```
This function does just as it says, It takes the received UID, sanitizes and binds it, then uses the information from the query to create paths for everything that needs to be deleted.
First it runs a check to make sure the query to get information from the database succeeds, if this is successful it then checks to see if there is anything returned from the database query, if nothing is returned then the function returns false.
Should The previous if statement be true it then attempts to delete every single folder, subfolder, and file from the series directory.
After it finishes its attempts it checks to see if the series folder exists anymore, should it exist it will delete it and run the database delete query, should it not exist it will forget attempting to delete anything and just run the database delete query.
Should the database query be successful it returns true, should it be unsuccessful it returns false. 

No fallbacks here either for the case of an unsuccessful deletion from the database. The data in the database will still make appear on the website as though the series was there, the title, description and etc data will still be in the database but will not exist in the folder. This also does not yet attempt to delete the chapters linked to the series if there are any. Future update this will be fixed and included.