## What are hexadecimals?

Hexadecimals, also known as _hex codes_, are a way to represent colors using a base-16 system of integers `0-F`. 
* Each hex code has six digits and is often written with pound symbol in front.
   * Darker colors are indicated by low values. For example, pure black is represented as `#000000`. In contrast, bright colors are indicated with high values. The brightest color is white, which has a hex code of `#FFFFFF`.
   * The first two digits of a hex code represent the red color channel, the second two digits represent the green color channel, and the last two digits represent the blue color channel. So, if you want to represent pure red, the hex code will be `#FF0000`, pure green would be `#00FF00`, and pure blue would be '#0000FF'.
   * Intermediate colors are represented by more complex combinations of the R, G, and B channels. For example, magenta is `#FF00FF` and orange is `FFA500`.
* By playing **`Hex Comb`** you will quickly become more familiar with how hexadecimals are used to represent colors. Give the game a try and see for yourself!


## Playing the Game

### How to open the game
Once the game is successfully installed (see the [installation instructions](https://github.com/weber1158/hexcomb/wiki/Installation)), you can open the **`Hex Comb`** app from any directory by typing the following command in the MATLAB Command Window:

```matlab
HexComb
```

That's it! No other coding is required.

### The interface
**`Hex Comb`** has a very simple interface:

![Screenshot](https://github.com/user-attachments/assets/39240ee4-9594-4da8-a447-4ee8f2a31cf7)

The colors of the six main boxes are randomized each time you open the app or start a new game. To play, follow these instructions:

1. Type a valid 6-digit hexadecimal code into each box. It does not matter if you use lowercase or uppercase letters. Including the "#" is not required.
2. Click the `Submit` button to view the scores for your first attempt. An example of the result may look like this:
 
![Attempt1](https://github.com/user-attachments/assets/5e8d47c6-6aec-420c-afd5-e0d8aa30a2b0)

3. The accuracy of each of your guesses is shown in the colored areas, and the overall accuracy score is given in the middle of the screen. A small box in each colored area shows the true color of your guesses.

4. You get five attempts each game. Each time an attempt is made, one of the gray boxes in the `Attempts Remaining` area will turn white. When you run out of attempts, the game will end and you will be prompted to start a new game.

5. Click the `Reset` button to start a new attempt. The scores will be replaced by your previous guesses so that you can make modifications. But be warned--once you hit the `Reset` button the smaller boxes showing the colors of your previous guess will disappear! This is an intentional feature meant to keep the game a bit more challenging.

### Statistics
All of your games will be permanently tracked in a spreadsheet on your local machine. You can view the statistics for all of the games that you have ever played by clicking the bar graph icon next to the `Submit` button. Clicking this button will open a new figure window showing a histogram of the scores from all of your games. You can reset the spreadsheet by navigating to the `...\private\hexCombStatistics.xlsx` file on your local machine and deleting the data below the header line.
