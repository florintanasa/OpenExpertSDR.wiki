# Power calibration
For this step we need:
* dummy load - minimum 10W;
* power-meter - with minimum 0-10W scale;
* voltmeter with a.c. scale.

First we prepare to connect the dummy load to power-meter at **Antenna** connector and **Transmitter** from power-meter to antenna socket from G59/G11 using short 50 ohm cables. 

Then we check the cable from line out from sound card **do not be connected** at our SDR board.

After that we check the output to our sound card to have volume set at 100%.
In linux we open an console and with **alsamixer** command we check volume to our sounde card and set to 100% if is not.
My sound card is Xonar U7:

<a href="http://www.zimagez.com/zimage/capturdeecran2016-12-0109-37-28.php">
  <img src="http://www.zimagez.com/miniature/capturdeecran2016-12-0109-37-28.php" />
</a>