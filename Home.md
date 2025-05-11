# Pybox
---

## Download project
Download this [zip file](https://github.com/franeum/naba-pybox/archive/refs/heads/main.zip) and decompress it 

## Installing OS

1. While holding down the `boot` button connect the card to the computer via the USB cable
2. Once the new partition called `RPI-RP2` appears, copy the file `adafruit-circuitpython-waveshare_rp2040_zero-en_US-9.2.7.uf2` into it
3. A new partition called `CIRCUITPY` appears, copy all the files and directories contained in the `dependencies` folder into the `lib` folder
4. Open `thonny` and configure it to use python inside the pybox board

## Configuring `thonny`
1. Open `thonny` 
2. Go to `options/interpreter` menu
3. From the first drop-down menu choose `circuitpython (generic)`
4. From the second drop-down menu choose the port of the board (the name may change depending on the computer used)
5. Press `ok`