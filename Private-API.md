# Create Whiteboard

Method name:
* private/create-wb

Method type:
* POST

Parameters:
* layout
* boardName
* userID

# Edit Sticky Note

Method name:
* public/dit-st

Method type:
* POST

Parameters:
* snID
* content 
* position

# Delete Sticky Note

Method name:
* private/delete-st

Method type:
* POST

Parameters:
* snID

# Result

* Return message (error):
```
{
 	"error": true,
 	"message": "error message"
}
```

* Return message (success):
```
{
 	"error": false,
 	"message": ...
}
```