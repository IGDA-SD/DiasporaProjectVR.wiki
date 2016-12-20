#General#
This project was initially just to experiment with functional style programming, so the style gets a little weird.   
In general the idea is to keep all data constant, but because this is a game, and things do in fact need to change, all characters will have some mutable data. An example of mutable data can be seen in the PlayerData.cs file.   
* All mutable data should be enclosed in a Region named Mutable Data for clarity.  
* Objects should be separated into two classes, one class for data, and one for methods.  
* No methods should modify the data of another class.
* Only mutable data should be modified at all, and only when absolutely necessary.   
* All non-unity methods should be created in the form of extension methods.   
* Unity methods, such as Update() should be used as little as possible.
