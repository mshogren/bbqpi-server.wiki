### Circuit Design

![bbqpi Breadboard Diagram](https://github.com/mshogren/bbqpi-server/blob/master/diagrams/bbqpi_bb.png)

### GPIO

One important thing that trips me up from time to time is making sure that the server has permissions to access the GPIO pins I am using. I use the [gpio utility](http://wiringpi.com/the-gpio-utility/) from the [WiringPi project](http://wiringpi.com).

If you are using Raspbian Jessie it can be install using:

```
sudo apt-get install wiringpi
```

There is also a wrapper for WiringPi available as an npm package called [pi-gpioutil](https://www.npmjs.com/package/pi-gpioutil).

Note the pin I am using for the fan is exported by the gpio utility using its BCM-GPIO pin number which is 19. Unfortunately WiringPi uses a different numbering scheme to write to the pin where it is number 24. For more see [this](https://pinout.xyz/pinout/wiringpi).