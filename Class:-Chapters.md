## Variables
```php
    // Columns
    public $UID;
    public $Series;
    public $Title;
    public $ChNum;
    public $Rar;
    public $Pages;
    public $Folder;
    public $ExistingFolder;
```

Pretty simple start off, same as every class. There is a variable for every single column in the database.
**$UID** is the individual chapters unique identifier.
**$Series** is the series UID that specific chapter is linked to.
**$Title** is the name of the chapter.
** $ChNum** is the chapter number, Chapter 1, Chapter 1.1 for instance.
**$Rar** is the variable used for handling the **ZIP/7z/Rar** Files. It is not actually inserted into the database.
**$Pages** is the number of pages extracted from the **$Rar** file.
**$Folder** is the newly created folder that stores that specific chapters images.
**$ExistingFolder** is called **seriesFolder** in the database, this is used for a few different things, but usually to store locations for path creating on insert and delete. Often has the series folder for chapters in it.


## DB Connector
```php
    public function __construct($db)
    {
        $this->conn = $db;
        $this->conn->setAttribute(PDO::ATTR_ERRMODE, PDO::ERRMODE_EXCEPTION);
    }
```
Similar to the series class, only difference is it does not run any checks to see if there is an existing folder. It assigns the connection to the database from the variable passed to the class in initialization.
**setAttribute** Is set so that the errors from PDO are more detailed and not just *Hey something happened good luck*.

## Display
```php
public function display()
    {
        $query = "SELECT * FROM " . $this->table . "";
        $stmt = $this->conn->prepare($query);
        $stmt->execute();
        return $stmt;
    }