# Create WB

<blockquote>
USE collaboard;
DROP procedure IF EXISTS createWhiteBoard;

DELIMITER $$
USE collaboard$$
create procedure createWhiteBoard(in inputIdLayout int,in inputBoardName varchar(100),in inputIdUser int)
begin
declare varLayout, varUser ,varLastId INT;

select min(idLayout) into varlayout from layout where idLayout=inputIdLayout;
select min(idUser) into varUser from user where idUser=inputIdUser;
if (varLayout is not null) then
insert into whiteBoard values(null,inputIdLayout,inputBoardName,curdate());
select last_insert_id() INTO varLastId;
else 
insert into layout(idLayout,layoutName) values(inputIdLayout,'Layout test');
insert into whiteBoard values(null,inputIdLayout,inputBoardName,curdate());
select last_insert_id() INTO varLastId;
end if;
if (varUser is not null) then
insert into userwhiteboard values(varLastId,inputIdUser,2);
else 
insert into user values(inputIdUser,'testname','testemail','testpass');
insert into userwhiteboard values(varLastId,inputIdUser,2);
end if;
    
end$$

DELIMITER ;
</blockquote>

# Create ST
<blockquote>
DROP procedure IF EXISTS `createStickyNote`;

DELIMITER $$
USE `collaboard`$$
create procedure createStickyNote(in inputIdUser int,in inputIdGroup int)
begin
declare varColor INT;
select min(idColor) into varColor from color;
IF(varColor is null)then
insert into color values (null,'FFFFFF');
select min(idColor) into varColor from color;
end if;

INSERT INTO stickynote VALUES(null,0,CURDATE(),inputIdGroup,inputIdUser,varColor);

end$$

DELIMITER ;
</blockquote>

#Delete ST
<blockquote>
DROP procedure IF EXISTS `deleteStickyNote`;

DELIMITER $$
USE `collaboard`$$
create procedure deleteStickyNote(in inputIdSticky int)
begin
delete from stickynoteline where stickynoteline.idStickyNoteFK=inputIdSticky;
delete from stickynote where stickynote.idSticky=inputIdSticky;
end$$

DELIMITER ;
</blockquote>

#Edit ST
<blockquote>
DROP procedure IF EXISTS `editStickyNote`;

DELIMITER $$
USE `collaboard`$$
create procedure editStickyNote(in inputIdSticky int,in inputLineContent varchar(255), in inputIdLine int)
begin


UPDATE stickynoteline
SET lineContent=inputLineContent
WHERE (idLineFK,idStickyNoteFK)=(inputIdLine,inputIdSticky);

end$$

DELIMITER ;
</blockquote>

#WB Content
<blockquote>
DROP procedure IF EXISTS `whiteBoardContent`;

DELIMITER $$
USE `collaboard`$$
create procedure whiteBoardContent(in inputIdWhiteBoard int)
begin

select idSticky,stickyIndex,stickyDate,indexLine,lineContent
from whiteBoard join groupo on
whiteBoard.idWhiteBoard=groupo.idWhiteBoardFK
join stickyNote on groupo.IdGroup=stickyNote.idGroupFK
join StickyNoteLine on 
stickyNoteLine.idStickyNoteFK=stickyNote.idSticky
join line on line.IdLine=stickyNoteLine.idLineFK
where idWhiteBoardFK=inputIdWhiteBoard;

end$$

DELIMITER ;
</blockquote>

#WB User
<blockquote>
USE `collaboard`;
DROP procedure IF EXISTS `whiteBoardByUser`;

DELIMITER $$
USE `collaboard`$$
create procedure whiteBoardByUser(in inputIdUser int)
begin
	select idWhiteBoard,boardName,idLayoutFK,boardDate,description from whiteboard join userwhiteboard on
    whiteboard.idWhiteBoard=userwhiteboard.idWhiteBoardFK join
    user on userwhiteboard.idUserFK=user.IdUser join role on
    userwhiteboard.idRollFK=role.idRole
    where user.IdUser=inputIdUser;
    
end$$

DELIMITER ;
</blockquote>