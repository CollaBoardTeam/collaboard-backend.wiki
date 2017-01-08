All the procedures used on the collabord project are desbribed here bellow:

## SET PROCEDURES
* <b>CreateWhiteBoard(idLayout,boardName,idUser)</b> <br/>
This procedure creates a new white board and links it to the user that has created it.
* <b>CreateStickyNote(idUser,lineContent,stickyIndex,idWhiteBoard,idColor,idLayout)</b> <br/>
This procedure creates a new sticky note and fixes the position of the sticky note on the group but also the color and the content of each line of the sticky note.
* <b>createGoupWB(idWhiteBoard,groupName)</b> <br/>
This procedure creates new content groups for a white board with specific names-



## GET PROCEDURES
* <b>whiteBoardContent(idWhiteBoard)</b> <br/>
This procedure get all the groups, sticky notes and information of sticky notes that exists for a specific whiteboard.
* <b>whiteBoatdByUser(idUser)</b> <br/>
This procedure gets all the whiteboards for which a user is an active member or the owner.

## UPDATE PROCEDURES


## DELETE PROCEDURES


