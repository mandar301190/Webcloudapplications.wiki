# Task-1

**Tetris Game.** 
1. When same color blocks are in single row, that row should collapse. 
2. Include sound track while playing the game.

_Screenshots:-_

![](https://github.com/mandar301190/Webcloudapplications/blob/master/Lab%20assignment%204/Documentation/1.png)
![](https://github.com/mandar301190/Webcloudapplications/blob/master/Lab%20assignment%204/Documentation/13.png)
* This code implementation shows simple **'Tetris Game'**. This is one of the common game which plays widely. For input side, specified sizes of blocks will be generated randomly and keeps on coming by delay of 1 sec. Each block can be arranged either vertically or horizontally.
* Idea set up is that when consecutive 4 blocks will be arranged in a single row and if that complete row will be filled, then that whole row will get eliminated including 4 blocks which has been arranged horizontally earlier.
* Given board shows User interface for game in which blue color texture image shows structure for building blocks. Once row will get eliminated, then Number of completed row will increment by 1. Depending on that score will also be incremented.  
* If user wants to begin game, then just have to press key space to get it started. Then randomly generated blocks will keep coming until all board will not be filled up or user unable to arrange them in a proper way. 
![](https://github.com/mandar301190/Webcloudapplications/blob/master/Lab%20assignment%204/Documentation/2.png)
* As you can see blocks are keep on coming. The small window on left side of actual game board structure shows upcoming block, so user gets an idea and can arrange them in next move.
![](https://github.com/mandar301190/Webcloudapplications/blob/master/Lab%20assignment%204/Documentation/3.png)
* As per the basic idea has been set, if 4 consecutive blocks will be arranged, then that whole row will get eliminated. So as you can see, coming block is yellow and it should arranged besides yellow block which has been already there at the bottom. 
![](https://github.com/mandar301190/Webcloudapplications/blob/master/Lab%20assignment%204/Documentation/4.png)
* When yellow block will be arranged in horizontal way then whole row will get eliminated and number of rows will be incremented by 1, consequently score will get increased. You can see score in score section.
![](https://github.com/mandar301190/Webcloudapplications/blob/master/Lab%20assignment%204/Documentation/5.png)

![](https://github.com/mandar301190/Webcloudapplications/blob/master/Lab%20assignment%204/Documentation/6.png)
* This image also shows the same implementation where yellow blocks will get arranged in horizontal way, so the row which is filled up completely that will get eliminated.
![](https://github.com/mandar301190/Webcloudapplications/blob/master/Lab%20assignment%204/Documentation/7.png)

![](https://github.com/mandar301190/Webcloudapplications/blob/master/Lab%20assignment%204/Documentation/8.png)

![](https://github.com/mandar301190/Webcloudapplications/blob/master/Lab%20assignment%204/Documentation/9.png)

![](https://github.com/mandar301190/Webcloudapplications/blob/master/Lab%20assignment%204/Documentation/10.png)
* Few images above shows the same implementation as we discussed earlier. You can have a look on each one and can observe how rows are getting eliminated and eventually score get increased.
![](https://github.com/mandar301190/Webcloudapplications/blob/master/Lab%20assignment%204/Documentation/11.png)
* If user unable to arrange blocks properly then blocks will get increased as shown. 
![](https://github.com/mandar301190/Webcloudapplications/blob/master/Lab%20assignment%204/Documentation/12.png)
* The shown purple block is the last block that user could have been able to arrange, but it seems he could not. So, game will be terminated and final score will be displayed. If player wants to play again then have to restart.
