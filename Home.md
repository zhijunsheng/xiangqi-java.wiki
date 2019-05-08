To start, don't worry about GUI. Try for loop to print out an empty board like this:
 . . . . . . . . .
 . . . . . . . . .
 . . . . . . . . .
 . . . . . . . . .
 . . . . . . . . .
 . . . . . . . . .
 . . . . . . . . .
 . . . . . . . . .
 . . . . . . . . .
 . . . . . . . . .
We need a class like XiangqiBoard. XiangqiBrain or XiangqiEngine are all good names.

Create XiangqiPiece class and we can print out a full game board like this:
 R N B G K G B N R
 . . . . . . . . .
 . C . . . . . C .
 P . P . P . P . P
 . . . . . . . . .
 . . . . . . . . .
 p . p . p . p . p
 . c . . . . . c .
 . . . . . . . . .
 r n b g k g b n r
We can use int or String as type of rank. Eventually we introduce enum for the 7 ranks.