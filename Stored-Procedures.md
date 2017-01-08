All the procedures used on the collabord project are desbribed here bellow:

## SET PROCEDURES
* <b>CreateWhiteBoard(idLayout,boardName,idUser)</b> <br/>
This procedure creates a new white board and links it to the user that has created it.
* <b>CreateStickyNote(idUser,lineContent,stickyIndex,idWhiteBoard,idColor,idLayout)</b> <br/>
This procedure creates a new sticky note and fixes the position of the sticky note on the group but also the color and the content of each line of the sticky note.
* <b>createGoupWB(idWhiteBoard,groupName)</b> <br/>
This procedure creates new content groups for a white board with specific names.
* <b>addStickyNoteToGroup(idStickyNote,inGroup)</b> <br/>
This procedure moves a sticky note to a specific whiteboard group.



## GET PROCEDURES
* <b>getWhiteBoardContent(idWhiteBoard)</b> <br/>
This procedure get all the groups, sticky notes and information of sticky notes that exists for a specific whiteboard.
* <b>whiteBoatdByUser(idUser)</b> <br/>
This procedure gets all the whiteboards for which a user is an active member or the owner.
* <b>getColors()</b> <br/>
This procedure gets all the colors available for the sticky notes.


## UPDATE PROCEDURES
* <b>editStickyNote(idSticky,lineContent,idLine)</b> <br/>
This sticky sets the content of the lines of a sticky note.
* <b>changeStateWB(idWhiteBoard)</b> <br/>
This procedure allows the owner to lock or unlock the changes on a whiteboard.
* <b>changeGroupName(idGroup,groupName)</b> <br/>
This procedure allows the user to modify the name of a whiteboard group.
* <b>changeWhiteBoardName(idWhiteBoard,BoardName)</b> <br/>
This procedure allows the user to modify the name of the whiteboard.






## DELETE PROCEDURES
* <b>deleteSickyNote(idStickyNote)</b> <br/>
This procedure allow the user to remove a sticky note from a whiteboard
* <b>deleteWhiteBoard(idWhiteBoard,idUser)</b> <br/>
This procedure deletes the whiteboard if the user that makes the request is the owner of the whiteboard.





