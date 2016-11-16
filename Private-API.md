# Create Whiteboard

Method name:
* private/create-wb

Method type:
* POST

Parameters (Body):
* layoutID
* boardName
* userID

# Create Sticky Note

Method name:
* public/create-st

Method type:
* POST

Parameters:
* userID
* content
* position 
* wbGroupID

# Edit Sticky Note

Method name:
* public/edit-st

Method type:
* PUT

Parameters:
* snID
* contentLine
* lineID 
* position

# Delete Sticky Note

Method name:
* private/delete-st

Method type:
* DELETE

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
 	"message": "Sticky note deleted"
}
```