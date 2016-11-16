# Create Whiteboard

Method name:
* private/create-wb

Method type:
* POST

Parameters (Body):
* layoutID (Iteration 1 the value is **1**) 
* boardName
* userID (Iteration 1 the value is **1**) 

# Create Sticky Note

Method name:
* public/create-st

Method type:
* POST

Parameters:
* userID (Iteration 1 the value is **1**) 
* content
* position 
* wbGroupID (Iteration 1 the value is **1**) 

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