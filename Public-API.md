# Get whiteboards by user

Method name:
* public/wbs_by_user

Method type:
* POST

Parameters:
* userID

# Get Whiteboard Content

Method name:
* public/get_wb_content

Method type:
* POST

Parameters:
* wbID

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