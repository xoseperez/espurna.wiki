# Litesun LA WF7

|Property|Value|
|---|---|
|Manufacturer|[Litesun](https://linksprite.com)|
|Product page|[CE Smart Home Wi-Fi Smart Plug with Energy Monitoring, 2-pack sold by Costco in Canada for $20](https://www.costco.ca/ce-smart-home-wi-fi-smart-plug-with-energy-monitoring%2C-2-pack.product.100476838.html)|
|Wiki page||
|ESPurna issue|[#2281](https://github.com/xoseperez/espurna/issues/2281)|
|Build flag|`BLITZWOLF_BWSHPX_V23`|

Thanks to **[@zuberio](https://github.com/zuberio)** for the guide!

## Flashing

![IMG_20200122_130725](https://user-images.githubusercontent.com/6553824/85027514-05208380-b148-11ea-85ca-71367bda814e.jpg)
![IMG_20200122_130739](https://user-images.githubusercontent.com/6553824/85027520-05b91a00-b148-11ea-8e12-9f5e676137b8.jpg)
![IMG_20200521_131441](https://user-images.githubusercontent.com/6553824/85027522-05b91a00-b148-11ea-8628-b2cd75d9097e.jpg)
![IMG_20200521_131449](https://user-images.githubusercontent.com/6553824/85027524-0651b080-b148-11ea-8954-58c8ba7dab99.jpg)

## Tuya-convert

Compatible with Tuya-Convert if you've never paired with the app. IF you made the mistake (like me) of pairing these devices with the CE Smart Home app & also 'upgrading' the device WiFi firmware via said app (like me) - then Tuya-Convert won't work. So I measured out where to drill into the device casing in order to reach the TYWE2S: GPIO0, 3V3, GND, RX and TX pins for physical flashing.

Flashin://user-images.githubusercontent.com/6553824/85027525-06ea4700-b148-11ea-8b9a-339cdc2232a6.jpg)
![IMG_20200529_163645](https://user-images.githubusercontent.com/6553824/85027527-06ea4700-b148-11ea-975c-f2612900d34b.jpg)
![IMG_20200529_163840](https://user-images.githubusercontent.com/6553824/85027528-06ea4700-b148-11ea-8cf5-b3a58cffa19f.jpg)
![IMG_20200530_175013](https://user-images.githubusercontent.com/6553824/85027529-06ea4700-b148-11ea-9782-3f85bb32af4b.jpg)
![IMG_20200530_175045](https://user-images.githubusercontent.com/6553824/85027531-0782dd80-b148-11ea-8745-799d27dc8d05.jpg)
![IMG_20200530_175624](https://user-images.githubusercontent.com/6553824/85027532-0782dd80-b148-11ea-8971-f29e262e356b.jpg)
![IMG_20200601_094253](https://user-images.githubusercontent.com/6553824/85027534-0782dd80-b148-11ea-84a3-cb8345667a06.jpg)
![IMG_20200601_142253](https://user-images.githubusercontent.com/6553824/85027535-081b7400-b148-11ea-8d29-4ec6ea01ab12.jpg)

