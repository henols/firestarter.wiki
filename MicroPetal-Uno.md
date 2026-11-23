# MicroPetal Uno — experimental installation

**Not yet a working programmer. Socket outputs and memory commands remain disabled. No physical board has been flashed or validated.**

Pin mapping, assembly assumptions and implementation decisions are in the [firmware design record](https://github.com/henols/firestarter_fw/blob/main/platform/py32f071/DESIGN.md#micropetal-uno-r1-target). Until PR126 merges, use [its branch design record](https://github.com/AndersBNielsen/firestarter/blob/micropetal-uno-f071/platform/py32f071/DESIGN.md#micropetal-uno-r1-target).

## Build and install

From the firmware repository root:

```sh
cmake -S platform/py32f071 -B build/micropetal_uno -G Ninja \
  -DCMAKE_BUILD_TYPE=Release -DRURP_BOARD=micropetal_uno
cmake --build build/micropetal_uno
```

Outputs: `firestarter_micropetal_uno.elf`, `.bin`, `.hex`, `.map`.
The default `RURP_BOARD=py32f071` retains the original placeholder target.
CI builds both targets and attaches HEX/BIN files to each run. This change does
not publish releases or add a CLI auto-installer/board choice.

The buffer budget, receive backpressure and safety flag are specified in the
[bring-up design](https://github.com/AndersBNielsen/firestarter/blob/micropetal-uno-f071/platform/py32f071/DESIGN.md#bring-up-safety-and-buffers).

Use the chip's factory bootloader for now; a custom CDC self-flash bootloader is
deferred. The application still starts at `0x08000000` (no flash-map migration).
Use the factory **USB-HID ISP** path on this board, not the generic target's DFU
instructions. A possible external uploader is
[puyaisp](https://github.com/wagiminator/MCU-Flash-Tools/blob/main/puyaisp.py).
Installation on an actual R1 assembly remains unverified.

1. Keep the shield disconnected and the PROM socket empty.
2. With power off, shunt J3 pins **3–4** (PF8/BOOT0 to VCC), then connect USB or reset.
   BTN is not BOOT. Never shunt J3 5–6: that shorts +5 V to GND.
3. With a compatible `puyaisp`, use `puyaisp -t hid -f firestarter_micropetal_uno.bin`.
4. Power off, remove the BOOT shunt, then reconnect/reset.

SWD is available on J1: 1 GND, 2 PA14/SWCLK, 3 PA13/SWDIO, 4 VCC/reference.
Use a PY32F071-aware tool and do not feed debugger power into a USB-powered board.

## Acceptance before enabling the socket

Bench-validate the ARM shield-revision detection and physical control-register
mapping. Confirm the assembled F071 board has U4 DNP and VCCA follows VCC; verify
the shield divider voltage against VCCA. Then measure startup/reset states, every data value,
bus direction changes, latch/CE/OE sequencing, ADC calibration, USB transport and
PROM timing on an empty socket. Only after this evidence should a separate change
clear the single provisional flag that controls both command refusal and socket outputs. Recheck every shield revision's
physical high-voltage routes; a successful compile is not a hardware test.

Use the staged [board-arrival checklist](MicroPetal-Bring-up) to record evidence.
