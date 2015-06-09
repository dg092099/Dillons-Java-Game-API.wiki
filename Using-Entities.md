# Using entities

Some point in time, you may need to use some form of entity in your game. The API has some built in functions regarding entities. To create an entity, you need to give it a sprite immediately. After that, you can execute several methods to do many things to the entity.

You can tell the entity to jump, to do this, you call setJumpGravityOverride followed by jump which takes a parameter, how high to jump. You can also tell the entity to follow another entity using the auto pilot feature. So far, there is only a straight line follower. You can call setDirection with either degrees or with a velocity. You can also set how fast the entity falls, or if it falls at all. The entities can have health also, there isn't code to automatically destroy the object if it dies however. 