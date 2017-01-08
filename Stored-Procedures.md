All the procedures used on the collabord project are desbribed here bellow:

## SET PROCEDURES
* <b>CreateWhiteBoard(idLayout,boardName,idUser)</b> <br/>
This procedure creates a new white board and links it to the user that has created it.
* <b>CreateStickyNote(idUser,lineContent,stickyIndex,idWhiteBoard,idColor,idLayout)</b> <br/>
This procedure creates a new sticky note and fixes the position of the sticky note on the group but also the color and the content of each line of the sticky note.
* <b>createGoupWB(idWhiteBoard,groupName)</b> <br/>
This procedure creates new content groups for a white board with specific names.
* <b>createLayoutWB(LayoutName,idWhiteBoard)</b> <br/>
This procedure creates a new layout name and sets the whiteboard to use this layout.
* <b>inviteUsers(idOwner,userEmail,idWhiteBoard)</b> <br/>
This procedure allows the owner of a whiteboard to invite users to be part of this whiteboard.
* <b>registerUser(userName,userEmail,password)</b> <br/>
This procedure allows to resgister a new user .






## GET PROCEDURES
* <b>getWhiteBoardContent(idWhiteBoard)</b> <br/>
This procedure get all the groups, sticky notes and information of sticky notes that exists for a specific whiteboard.
* <b>whiteBoatdByUser(idUser)</b> <br/>
This procedure gets all the whiteboards for which a user is an active member or the owner.
* <b>getColors()</b> <br/>
This procedure gets all the colors available for the sticky notes.
* <b>getLayouts()</b> <br/>
This procedure returns all the existing sticky note layouts.
* <b>checjInvitation(idUser)</b> <br/>
This procedure checks if there are pending invitations for a specific user.
* <b>getUserWB(IdWhiteBoard)</b> <br/>
This procedure returns all the users that are members of a whiteboard.
* <b>getLayoutbyId(idlayout)</b> <br/>
This procedure retruns the name of the layout.
* <b>authenticateUser(userEmail,password)</b> <br/>
This procedure allows the user to make the login and to access the application.


## UPDATE PROCEDURES
* <b>editStickyNote(idSticky,lineContent,idLine)</b> <br/>
This sticky sets the content of the lines of a sticky note.
* <b>changeStateWB(idWhiteBoard)</b> <br/>
This procedure allows the owner to lock or unlock the changes on a whiteboard.
* <b>changeGroupName(idGroup,groupName)</b> <br/>
This procedure allows the user to modify the name of a whiteboard group.
* <b>changeWhiteBoardName(idWhiteBoard,BoardName)</b> <br/>
This procedure allows the user to modify the name of the whiteboard.
* <b>addLineToSticky(idSticky, lineContent,lineIndex)</b> <br/>
This procedure allows to user to change the content of each line of a sticky note.
* <b>setLayoutWB(idLayout,idWhiteBoard)</b> <br/>
This procedure sets the whiteboard with a specific sticky note layout.
* <b>addStickyNoteToGroup(idStickyNote,inGroup)</b> <br/>
This procedure moves a sticky note to a specific whiteboard group.
* <b>acceptInvitation(idInvitation,IdWhiteBoard,IdUser)</b> <br/>
This procedure allows a user to accept a pending invitation. After this action the invitation will be removed from the database.
* <b>deleteInvitation(idInvitation)</b> <br/>
This procedure allows a user to refuse a pending invitation. After this action the invitation will be removed from the database.
 

## DELETE PROCEDURES
* <b>deleteSickyNote(idStickyNote)</b> <br/>
This procedure allow the user to remove a sticky note from a whiteboard
* <b>deleteWhiteBoard(idWhiteBoard,idUser)</b> <br/>
This procedure deletes the whiteboard if the user that makes the request is the owner of the whiteboard.
* <b>deleteGroup(idGroup)</b> <br/>
This procedure deletes a group from the whiteboard if there is at least two groups.






