DES is the name of the full color epaper display, manufactured by Good Display, with 16 parallel data input lines that seem to respect the 40 pin standard that is used also by Eink.com

![DES 4096 color epaper](https://user-images.githubusercontent.com/2692928/129537982-d10f5339-c08b-43ba-9753-b0bd1044baa3.jpg)

* **Test epaper:** 10.1" DES
* **Resolution:** 2232 W * 1680 H
* **Buffer size:** (2232 x 1680 x 4)/8 = 624960 bytes. Not 100% sure about this, check alternative size in notes below after [Kaleido comparison](#alternative-theory-about-the-pixels--buffer).
* **Controller:** [Fitipower EK79631](https://v4.cecdn.yun300.cn/100001_1909185148/EK79631%20rev%201.0.pdf)

**Q:** About this new [Goodisplay DES Technology](https://goodereader.com/blog/e-paper/des-display-electronic-slurry-is-next-generation-e-paper), how do they can achieve 4096 color combination?

![DES color eink Good display](https://pbs.twimg.com/media/E8P0ndpWEAA3qgu?format=jpg&name=small) 

>Similar concept from eink.com that is called Kaleido (Ex. Hisense A5 mobile phone):

![Eink Kaleido](https://pbs.twimg.com/media/E7aO6tLX0AMC4PZ?format=jpg&name=small)


![Kaleido detail](https://user-images.githubusercontent.com/2692928/129584880-a3cda4a4-3d60-46bb-abab-cc0436220374.PNG)

Every pixel consist of a Red, Green and Blue color filter on the top of 3 eink cells per pixel, that have 16 levels of Gray: 4 bits per color.
**RGB444** 12 bits per pixel. This eink cells are between the Color filter and the white background, so you can reduce what amount of light reflects on each color. 

**As an example, being 0 transparent and 16 full black (Also opaque to light)**

Full white: R: 0  G: 0 B: 0  All epaper cells stay unactive, they let full light pass and reflect on the background.

```
Red  Green Blue
0000 0000  0000
```

All red  : R: 0  G: 16 B: 16 Only Red light reflects, others are opaque, and do not reflect green/blue.

```
Red  Green Blue
0000 1111  1111
```

Black    : R: 16 G: 16 B: 16 All 3 colors are turned off since the epaper in between turns black. You don't see full black as with the 2 color epaper, is kind of a very dark gray if you look with the microscope. But zooming out is black to the eye as I can see on my Hisense color epaper phone.

Yellow   : R: 0  G: 0  B: 16 Only blue is suppressed, so we see only a strong mix of Red/Green.

All this is my theory after inspecting this with a microscope. Is still not completely clear how it's done since obviously if to make Red, you need to add two black cells to GB, then you will have kind of dark red. But it's not really like this, since the background is white, and you still will see red zooming out on the macro view.

### Alternative theory about the pixels / buffer

Checking a video review of the book reader BOOX Nova 3 that uses a 7.8" Eink Kaleido technology, it comes with 2 different resolutions:

Black & White   : 1404 x 1872 (300 dpi)
Color resolution:  468 x 624  (100 dpi)

If that is the case with this epaper also, then we are calculating wrong the buffer size: 

Buffer size: (2232 x 1680 x 12)/8 = 5624640 bytes (This is what I initially though)

That will be if each pixel has the 3 RGB components. Now if it's the same as Kaleido, then the calculation will be different:

**Buffer size:** (2232 x 1680 x 4)/8 = 624960 bytes  

OR if we make the Width and Height /3;

(744 x 560 x 12) /8 that gives of course the same buffer size that is aprox. 625Kb that is still big but sounds doable at good speed using 16 bit parallel communication.
It also means that the resolution is divided always by 3 when Color is used.

Now what I still do not understand is how they switch from color mode to black/white mode if the color filter is always there. But it may well be that turning the pixel fully black that is how they do it, since independantly of what transparent color has on the top, no light will reflect and we will see black. Will test this as soon as the controller comes to update this page with the right details.

[Video of 10.1" DES color epaper refresh](https://www.youtube.com/watch?v=BYmtYf31KOQ)
