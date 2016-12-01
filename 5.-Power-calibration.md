# Power calibration
For this step we need:
* dummy load - minimum 10W;
* power-meter - with minimum 0-10W scale;
* voltmeter with a.c. scale.

First we prepare to connect the dummy load to power-meter at **Antenna** connector and **Transmitter** from power-meter to antenna socket from G59/G11 using short 50 ohm cables. 

Then we check the cable from line out from sound card **do not be connected** at our SDR board.

After that we check the output to our sound card to have volume set at 100%.

In linux we open an console and with **alsamixer** command we check volume to our sound card and set to 100% if is not.
My sound card is Xonar U7:

<a href="http://www.zimagez.com/zimage/capturdeecran2016-12-0109-37-28.php">
  <img src="http://www.zimagez.com/miniature/capturdeecran2016-12-0109-37-28.php" />
</a>

We connect the wire from a.c. voltmeter at jack 3,5mm from line out sound card cable at GND and tip, then we press **Start** button from 50Hz sound generator and the we write reading voltage values in **Out voltage** box like in next picture:

<a href="http://en.zimagez.com/zimage/oesdr8.php" target="_blank" title="Photo hosted by zimagez.com"><img src="http://en.zimagez.com/miniature/oesdr8.png" alt="Photo hosted by zimagez.com" /></a>

Then we insert 3,5mm jack in socket from out SDR G59/G11 and we check if slider for **Drive** is set to 100% and press **TONE** button. With eyes on power-meter we change values for **Power correction** what correspond with our band choose. Lower values up the output power and upper values down the output power. 

<a href="http://en.zimagez.com/zimage/oesdr9.php" target="_blank" title="Photo hosted by zimagez.com"><img src="http://en.zimagez.com/miniature/oesdr9.png" alt="Photo hosted by zimagez.com" /></a>

We make this for all band from 160m to 6m. G11 can got at output 10W for 160m-10m and 6W at 6m, depend by how best we made our filter, etc. At mine G11 this is values for **Power correction**:

<a href="http://en.zimagez.com/zimage/oesdr10.php" target="_blank" title="Photo hosted by zimagez.com"><img src="http://en.zimagez.com/miniature/oesdr10.png" alt="Photo hosted by zimagez.com" /></a>




