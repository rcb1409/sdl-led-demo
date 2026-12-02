# Run the self-driving lab with the real board, over USB

```
 notebook on your laptop  <-- one USB cable -->  Pico W + RGB light + light sensor
```

No Wi-Fi, no broker, no passwords. You never copy a program onto the board: the notebook sends
it over the cable each time it connects.

## 1. Connect the hardware

1. Push the Pico W into the purple Maker Pi Pico board (USB connector at the edge of the board).
2. Plug the sensor cable into the AS7341 sensor and into any **Grove** port.
3. Plug the USB cable into the Pico, and the other end into your laptop. If your laptop only has
   USB-C, put a USB-C adapter on the end.

## 2. Open the notebook

**Mac:** double-click `start_usb_notebook.command`. (If macOS blocks it, use the command below.)

**Windows, Linux, or Mac in a terminal**, from this folder:

```bash
pip install -r requirements.txt
```

```bash
jupyter lab sdl_usb_demo.ipynb
```

## 3. Run it

Click the first cell and press **Shift + Enter**, again and again, reading as you go. The one
step that needs your hands is **Step 3**: point the sensor at the RGB light from 3 to 4 inches
(8 to 10 cm) away, until the whole row of small lights is on and the notebook says **GOOD**.
Tape the sensor in place, for example to the box the board came in.

Then **Step 5** is a worked example with a target you know (blue: wrong, red: closer, orange:
correct), **Step 6** is your turn to find a secret color, and from **Step 7** the computer plays.

## What the lights mean

| Light | Meaning |
| --- | --- |
| Small green light on the Pico | The notebook is connected |
| Big RGB light | The color being tested |
| Row of 10 small lights (GP6 to GP15) | The score: more lights = closer to the target |
| RGB flashes green 3 times, rising beeps | Correct, a match |
| RGB flashes red 3 times, low beeps | A problem: read the message in the notebook |

The buzzer has a mute switch next to it.

## If something goes wrong

| What you see | What to do |
| --- | --- |
| `No Pico found` | Push the cable in at both ends. Try another cable: some only carry power. If it's a new Pico, set it up first (below). |
| `could not open it` | Close Thonny and any other notebook that uses the board. On Linux, you may need to join the `dialout` group. |
| `can't find the light sensor` | Push the sensor cable in firmly at both ends, then run Step 1 again. |
| `TOO WEAK` in Step 3 | Point the sensor's chip side at the RGB light, move it closer, or shade it from the room light. |
| `Lost the Pico` | Plug it back in and run Step 1 again. |
| Never reaches a match | The sensor moved. Redo Step 3, then measure the target again (Step 6a). |

## Set up a new Pico (once per board, about 2 minutes)

A new Pico is empty. It needs **MicroPython**, and nothing else: no `main.py`, no libraries, no
Wi-Fi settings.

**The easy way, from the notebook:** run **Step 0b** to check the Pico and **Step 0c** to install
MicroPython. The notebook downloads the right file and copies it over. If it asks, unplug the
Pico, hold down its white **BOOTSEL** button while you plug it back in, then let go. No program
can press that button for you.

**By hand**, if that doesn't work:

1. Download the latest `.uf2` file (under **Releases**, not Preview) for your board:
   - Pico W or Pico WH (the one in this kit): <https://micropython.org/download/RPI_PICO_W/>
   - Other models need their own file: pick yours at <https://micropython.org/download/>.
2. Unplug the Pico. Hold down **BOOTSEL** while you plug it into the laptop, then let go. A drive
   called **RPI-RP2** appears, like a USB stick.
3. Drag the `.uf2` file onto that drive. The drive disappears by itself: that means it worked
   (a "disk not ejected properly" message is fine).

**No internet in class?** Put the downloaded file (`RPI_PICO_W-20260824-v1.29.0.uf2`) in this
folder beforehand. Step 0c uses it instead of downloading.

MicroPython stays on the Pico when you unplug it, so you never do this again for that board.

## What is running on the Pico?

| Where | What | Who puts it there |
| --- | --- | --- |
| Pico, permanent | MicroPython | You, once (above) |
| Pico, memory only | `pico_board.py`: drives the lights, reads the sensor | The notebook, every time it connects (Step 1) |
| Laptop | The notebook and `pico_usb.py`: choose colors, score, plot, optimize | You |

Unplug the Pico and `pico_board.py` is gone from it; run Step 1 and it is back. To change what the
board does, edit `pico_board.py` on the laptop and run Step 1 again. If the Pico has its own
`main.py`, it is left alone: Step 1 stops it, and it starts again the next time you plug in.
