There's no light in my shower, and no outlet close enough to run a light without draping annoying cord over the entryway.  I've been thinking since I moved in that I should make a battery-fueled LED clip light that I can affix to the shower door.

For this week's homework, I'm trying to use the BME 280 to make one that goes on automatically when I turn on the shower.  Conveniently, shortly after I turn on the shower there is a rapid change in humidity.

In order to find out just how rapid the change in humidity is, I used the test readout program we worked on in class, and added timestamps to the printout, so I could track changes over time:

[readout of BME280 with timestamps](https://github.com/AMJ00/shower-light/blob/master/humidity%20change%20test%2010.23.rtf)

There's a period during which the humidity rises rapidly, about 4% per second.

This is based on an initial humidity of about 45%.  Note also that the temperature is about 25C, or 77F.  The temperature outside was about 50F when I did the test.  Average humidity in New York is reported to be about 63%, and fairly consistent month to month.  I'm guessing the lower indoor humidity will be fairly low during the winter months, when the heat is on in my apartment.  Still, it seems best to err on the side of accounting for less dramatic changes in humidity.  I should run tests during the summer as well, and during other events likely to cause changes in humidity, such as sudden rainstorms.  Until then, to produce the code I went with a change in humidity of 4% over the course of 4 seconds.

Here is the code as it stands now:

[code](https://github.com/AMJ00/shower-light/blob/master/shower_light.ino)

Unfortunately it's not working yet.  One very dumb thing is that I'm not sure what syntax to use to get the BME data into the array.  I tried googling it and couldn't figure it out.  I also couldn't solve this error message:

[screenshot of code error](https://github.com/AMJ00/shower-light/blob/master/shower%20light%20code%20error%202018-10-24%20at%208.23.36%20AM.png)

After I troubleshoot these issues I'd like to rebuild the electronic component with a brighter LED and battery power.  I've purchased some perfboard, a soldering iron, and metal clips for this purpose.  But here's how the prototype is wired in the interim:

[photo of wiring](https://github.com/AMJ00/shower-light/blob/master/LED%20wired%20to%20humidity%20sensor.jpg)





