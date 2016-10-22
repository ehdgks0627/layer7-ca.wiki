Welcome to the layer7-ca wiki!


##all return result ended with '@'

#API
<pre><code>
usage : server/register.php
method : post

data : id=( );pw=( );nickname=( );
return : 1 or 0 (success, failure)
================================
usage : server/login.php
method : post

data : id=( );pw=( );
return : key=( )-nickname=( ) or 0
================================
#id = 방 고유 번호, key = 유저 고유 번호
usage : server/room.php
method : post

data : type=list
return : id=( )-pw=( )-owner=( )-max=( )-now=( )-started=( );... #pw 는 1 or 0 으로 비밀방인지 체크

data : type=join;nickname=( );key=( );id=( );pw=( ); #pw는 선택
return : 1 or 0

data : type=leave;nickname=( );key=( );id=( );
return : 1 or 0

data : type=create;max=( );owner=( );pw=( ); #pw는 선택
return : id=( ) or 0

data : type=destroy;id=( ); #방 인원이 전부 나갈때 호출
return : 1 or 0

data : type=user_list;id=( );
return : nickname=( );...
================================
usage : server/character.php?
method : post

data : type=create;key=( )-room=( )-x=( )-y=( )-power=( )-vehicle=( )-bubbled=( )-lived=( );... #vehicle 코드 정의 필요
return 1 or 0

data : type=list;
return : key=( )-lived=( )-x=( )-y=( )-power=( )-vehicle=( )-bubbled=( );

data : type=query;key=( );x=( );y=( );power=( );vehicle=( );bubbled=( );lived=( );
return : 1 or 0

data : type=delete;key=( );
return : 1 or 0
================================
server/item.php?
method : post

data : type=create;room=( );x=( );y=( );itype=( );
return : pr_key=( ) or 0

data : type=list;room=( );
return : x=( )-y=( )-itype=( )-ate=( );

data : type=query;ate=( );pr_key=( );
return : 1 or 0
================================
server/bubble.php?room_id=( )
method : post

data : type=create;room=( );x=( );y=( )
return : bu_key=( ) or 0

data : type=list;room=( );
return : x=( )-y=( )-ate=( );

data : type=query;ate=( );bu_key( );
return : 1 or 0
</code></pre>

#SQL
###ca2016
1. key = 개인 식별 고유 번호
2. pr_key = 아이템 식별 고유 번호
3. itype = 아이템 종류
4. bu_key = 물방울 식별 고유 번호
5. room = 방 식별 고유 번호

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
`bubbled` BOOL NOT NULL,
`lived` BOOL NOT NULL
)ENGINE=InnoDB;

CREATE TABLE `item`(
`pr_key` INTEGER NOT NULL AUTO_INCREMENT,
`room` INTEGER NOT NULL,
`x` INTEGER NOT NULL,
`y` INTEGER NOT NULL,
`itype` INTEGER NOT NULL,
`ate` BOOL NOT NULL,
PRIMARY KEY (`pr_key`)
)ENGINE=InnoDB;

CREATE TABLE `bubble`(
`bu_key` INTEGER NOT NULL AUTO_INCREMENT,
`room` INTEGER NOT NULL,
`x` INTEGER NOT NULL,
`y` INTEGER NOT NULL,
`lived` BOOL NOT NULL,
PRIMARY KEY (`bu_key`)
)ENGINE=InnoDB;

CREATE TABLE `room`(
`id` INTEGER NOT NULL AUTO_INCREMENT,
`pw` VARCHAR(32),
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