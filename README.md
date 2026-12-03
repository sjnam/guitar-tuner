# guitar-tuner

A real-time guitar tuner for macOS, with a terminal and a native GUI front end.
It detects pitch from the microphone using the YIN algorithm, implemented from
scratch in Go. The code is written as literate programs in Korean with
[GWEB](https://github.com/sjnam/gweb).

```text
   개방현  [A]  D   G   B   E   E
      A2    110.2 Hz   목표 110.00 Hz
   ♭ ────────────────────●┼─────────────────── ♯
      조금 낮음 ▲ 줄을 조여 주세요   -3.1¢
```

The display is in Korean; here it says the A string is slightly flat and should
be tightened.

## Requirements

- macOS with the Xcode Command Line Tools
- Go 1.26.4+
- GWEB (`gtangle` to build; `gweave` and LuaTeX for the PDFs)

## Usage

```sh
make run        # terminal
make run-gui    # GUI window
```

macOS asks for microphone access on the first run.

Both front ends take the same flags:

| Flag | Default | Description |
| --- | --- | --- |
| `-a4` | `440` | Reference frequency of A4 (Hz) |
| `-rate` | `44100` | Sample rate (Hz) |
| `-sensitivity` | `0.01` | Silence threshold (RMS); lower is more sensitive |

To pass them, run `make run` or `make run-gui` once to generate the Go files, then:

```sh
go run . -a4 442
go run ./gui -a4 442
```

## Source

Edit the `.gw` files; the `.go` files are generated from them.

| File | Contents |
| --- | --- |
| `pitch/pitch.gw` | Pitch detection, independent of audio input and display |
| `tuner.gw` | Terminal front end |
| `gui/gui.gw` | GUI front end, built with [Gio](https://gioui.org) |

Both front ends capture audio with [malgo](https://github.com/gen2brain/malgo).

```sh
make test     # run the tests
make all      # generate the Go files and the PDFs
make clean    # delete generated files
```
