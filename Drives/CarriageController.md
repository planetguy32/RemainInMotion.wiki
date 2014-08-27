# Carriage Controller

Carriage controllers move carriages under ComputerCraft (or OpenComputers, if OpenComponents is installed and an adapter is used) control. They expose one method, "move", which takes three arguments: the first is the direction to move (0 to 5, in order down, up, north, south, west, east); the second, whether to simulate motion or to actually move the carriage; the third, whether to leave the carriage controller in place. Calling this method causes the carriage to move (or check if it can move) one block in the specified direction.


Note that in v2.1.0, they are non-functional and untested, since ComputerCraft has not updated to Minecraft 1.7 yet.



They are crafted by surrounding a carriage motor with redstone repeaters.
