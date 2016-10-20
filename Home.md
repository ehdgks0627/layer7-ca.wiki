Welcome to the layer7-ca wiki!

#SQL
###ca2016
```sql
CREATE TABLE `user`(
`key` INTEGER NOT NULL AUTO_INCREMENT,
`id` VARCHAR(32) NOT NULL,
`pw` VARCHAR(32) NOT NULL,
`nick_name` VARCHAR(32) NOT NULL,
PRIMARY KEY (`key`)
)ENGINE=InnoDB;

CREATE TABLE `character`(
`key` INTEGER NOT NULL,
`room` INTEGER NOT NULL,
`x` INTEGER NOT NULL,
`y` INTEGER NOT NULL,
`power` INTEGER NOT NULL,
`vehicle` INTEGER NOT NULL,
`boubled` BOOL NOT NULL,
`lived` BOOL NOT NULL
)ENGINE=InnoDB;

CREATE TABLE `item`(
`x` INTEGER NOT NULL,
`y` INTEGER NOT NULL,
`type` INTEGER NOT NULL,
`ate` BOOL NOT NULL
)ENGINE=InnoDB;

CREATE TABLE `bubble`(
`x` INTEGER NOT NULL,
`y` INTEGER NOT NULL,
`lived` BOOL NOT NULL
)ENGINE=InnoDB;

CREATE TABLE `room`(
`id` INTEGER NOT NULL AUTO_INCREMENT,
`owner` VARCHAR(32) NOT NULL,
`max` INTEGER NOT NULL,
`now` INTEGER NOT NULL,
`started` BOOL NOT NULL,
PRIMARY KEY (`id`)
)ENGINE=InnoDB;

###rooms
CREATE TABLE `room_{room_id}`(
`user` VARCHAR(32) NOT NULL
)ENGINE=InnoDB;
```
<br>
#API
<pre><code>
usage : server/register.php
method : post

data : id=( );pw=( );
return : 1 or 0 (success, failure)
================================
usage : server/login.php
method : post

data : id=( );pw=( );
return : key=( )-nickname( ) or 0
================================
usage : server/room.php
method : post

data : type=list
return : id-owner-max-now-started;...

data : type=join;nickname=( );key=( );
return : 1 or 0

data : type=leave;nickname=( );key=( );
return : 1 or 0

data : type=create;max=( );owner=( );
return : id or 0

data : type=destroy;id=( );
return : 1 or 0

data : type=user_list;
return : nickname-nickname;...

================================
usage : server/character.php?
method : post

data : type=create;key=( )-room=( )-x=( )-y=( )-power=( )-vehicle=( )-boubled=( )-lived=( );... #vehicle 코드 정의 필요
return 1 or 0

data : type=list;
return : key=( )-lived=( )-x=( )-y=( )-power=( )-vehicle=( )-boubled=( );

data : type=query;key=( );x=( );y=( );power=( );vehicle=( );boubled=( );lived=( );
return : 1 or 0

data : type=delete;key=( );
return : 1 or 0
================================
server/item.php?room_id=( )
method : post

return : x=( )-y=( )-type=( )-ate=( );
================================
server/bubble.php?room_id=( )
method : get

return : x=( )-y=( )-power=( )-lived=( );
all return result ended with '@'
</code></pre>