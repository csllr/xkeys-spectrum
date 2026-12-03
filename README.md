# xkeys-spectrum

A music spectrum analyzer on the key backlights of a **P.I. Engineering X-keys XK-60**. The keys light up as bars,
blue at the bottom, purple in the middle and red at the top. It shows whatever is playing on your Linux desktop.

![X-keys XK-60 with its key backlights moving like the bars of a music spectrum analyzer](demo.gif)

- 8 bars from 40 Hz to 8 kHz, bass on the left
- 8 levels per bar, three colors from the blue and red LED of each key
- automatic gain, so quiet music fills the bars too
- only changed LEDs are sent, the X-keys takes about 500 LED commands per second
- no vendor software needed

> **Use at your own risk.** The X-keys was obviously never meant to be a light show. This is an unofficial hobby
> project, not affiliated with or supported by P.I. Engineering. It only sends LED commands and writes nothing to the
> device's memory, but it does so hundreds of times per second, far more than normal use.

## Requirements

- Linux with PulseAudio or PipeWire (`parec`, in Fedora `pulseaudio-utils`, in Debian/Ubuntu `pulseaudio-utils`)
- Python 3 with `numpy`, optionally `pyusb` (see [Endpoint modes](#endpoint-modes))
- an X-keys XK-60 (tested) or XK-80 (untested, `--model xk80`)

## Install

```bash
# Fedora: sudo dnf install python3-numpy python3-pyusb pulseaudio-utils
# Debian/Ubuntu: sudo apt install python3-numpy python3-usb pulseaudio-utils

install -m 755 xkeys-spectrum ~/.local/bin/
install -m 644 xkeys-spectrum.service ~/.config/systemd/user/
systemctl --user daemon-reload

# access to the X-keys for the logged-in user
sudo cp 70-xkeys.rules /etc/udev/rules.d/
sudo udevadm control --reload
sudo udevadm trigger --subsystem-match=usb --subsystem-match=hidraw
```

## Use

```bash
xkeys-spectrum                       # run in the foreground, Ctrl+C turns all keys off
systemctl --user start xkeys-spectrum    # or as a service
systemctl --user stop xkeys-spectrum
```

Toggle with one command, e.g. as a desktop keyboard shortcut or an X-keys macro key:

```bash
sh -c 'systemctl --user -q is-active xkeys-spectrum && systemctl --user stop xkeys-spectrum || systemctl --user start xkeys-spectrum'
```

In GNOME: *Settings → Keyboard → Custom Shortcuts*, command as above. If an X-keys key sends a key combination in
hardware mode (for example F17), you can bind that key directly.

## Tuning

| Option | Default | Effect |
|---|---|---|
| `--fmin`, `--fmax` | 40, 8000 | frequency range in Hz, split into logarithmic bands |
| `--tilt` | 4.5 | treble boost in dB per octave. Music has far more energy in the bass; without it everything happens on the left |
| `--range` | 30 | dB below the running peak at which a bar is empty. Larger = the lower rows stay lit more often |
| `--fall` | 0.5 | levels per frame a bar can drop. Smaller = calmer |
| `--source` | `@DEFAULT_MONITOR@` | audio source, see `pactl list short sources` |
| `--model` | `xk60` | `xk80` uses all 10 columns |

For a permanent change put the options into the service, e.g. with `systemctl --user edit xkeys-spectrum`.

## How it works

The XK-60 uses the same 10 × 8 grid as the XK-80, but some positions are missing because of its double-size keys.
Columns 3 and 8 only have keys in the top two rows, so they stay dark; row 3 has a gap in most columns.

Each key has a blue and a red LED. The X-keys takes 35-byte output reports on USB interface 0:

| Bytes | Meaning |
|---|---|
| `182, bank, value` | all keys of a bank: bank 0 = blue, 1 = red; value 0 = off, 255 = on |
| `181, index, state` | one key: index = (column − 1) × 8 + (row − 1), red LED = index + 80; state 0 = off, 1 = on, 2 = blink |

Columns are counted from the left, rows from the top. Nothing is written to the device's memory, so the LEDs and
the EEPROM do not wear out from the animation.

## Endpoint modes

The product ID depends on the endpoint mode set with the X-keys software (MacroWorks). In some modes interface 0 has
input and output and Linux creates a `/dev/hidrawN` node. In others it is output-only, the kernel binds no driver and
the script writes to the endpoint directly with `pyusb`. Both are handled automatically. Tested with product ID
`0x0461` (hidraw). The pyusb path worked with `0x0462` during development.

## License

MIT, see [LICENSE](LICENSE).
