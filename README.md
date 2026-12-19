# STM32F411CEU6 RFID door access controller

This is a simple test for an **RC522 / MFRC522 13.56 MHz RFID reader**. It
checks that the STM32 can communicate with the reader over SPI, then reads the
four-byte UID from a nearby card or key fob.

## Important safety rule

The RC522 module is a **3.3 V device**. Connect its `3.3V` / `VCC` pin only
to STM32 `3V3` — never to the external 5 V rail.

## Wiring

| RC522 label | STM32F411CEU6 pin | Meaning |
| --- | --- | --- |
| `3.3V` or `VCC` | `3V3` | 3.3 V power only |
| `GND` | any STM32 `GND` | ground |
| `SDA` or `SS` | `PA4` | SPI chip-select — **not I2C SDA** |
| `SCK` | `PA5` | SPI clock |
| `MISO` | `PA6` | data from RC522 to STM32 |
| `MOSI` | `PA7` | data from STM32 to RC522 |
| `RST` | `PB0` | reader reset |
| `IRQ` | leave unconnected | not used by this test |

### OLED wiring

| OLED label | STM32F411CEU6 pin |
| --- | --- |
| `GND` | `GND` |
| `VCC` | `3V3` |
| `SCL` | `PB6` |
| `SDA` | `PB7` |

The project probes the usual SSD1306 I2C addresses `0x3C` and `0x3D`.

### Magnetic reed door sensor

Use the passive, two-wire reed contact added to the project.  It needs no
separate power supply and its two wires have no polarity:

| Reed contact wire | STM32F411CEU6 pin |
| --- | --- |
| either wire | `PB1` |
| other wire | `GND` |

`PB1` uses its internal pull-up.  This firmware assumes a normally-closed
contact: with the magnet fitted and the door closed, the contact connects
`PB1` to `GND`, so `door_is_closed` is `1` and the OLED says `DOOR CLOSED`.
With the magnet moved away, the OLED says `DOOR OPEN`.

If your particular sensor shows those two labels in reverse, change only this
line near the top of `Core/Src/main.c`, then build again:

```c
#define DOOR_CLOSED_PIN_STATE GPIO_PIN_RESET
```

Change `GPIO_PIN_RESET` to `GPIO_PIN_SET`; do not add 5 V or an external
resistor to PB1.

### UART loopback diagnostic build

The separately packaged loopback diagnostic enables `UART_LOOPBACK_TEST`.
Remove the ESP32 TX lead from PA3 and connect STM32 `A2` (PA2 / USART2 TX)
directly to STM32 `A3` (PA3 / USART2 RX). It sends `TIME,12,34,56` locally
once per second. If the OLED time changes to 12:34, the STM32 receiver and
the A3 breadboard row are confirmed good.

### SG90 servo wiring

| SG90 wire | Connection |
| --- | --- |
| Brown | common `GND` |
| Red | regulated external `5V` |
| Orange/yellow | STM32 `PA0` |

Do **not** power the SG90 from STM32 `3V3`. The external 5 V ground and STM32
ground must be connected together. The servo starts at 0 degrees and moves to
180 degrees after a new card/key fob read while the door is closed. It stays
unlocked while the reed switch reports that the door is open, then returns to
0 degrees one second after the door closes. If the door is never opened, it
relocks after eight seconds.

### Buzzer wiring

The buzzer beeps once when a newly presented card/key fob is accepted. Do
**not** connect a bare buzzer directly to the STM32 pin. Use the 2N2222A
driver you already have:

```text
STM32 PB8 ---- 1 kOhm ---- Base (B), 2N2222A
Emitter (E) ---------------- common GND
Collector (C) -------------- buzzer negative pin
buzzer positive pin -------- buzzer's rated supply (normally external 5 V)
```

The external 5 V ground, STM32 GND, RC522 GND, and transistor emitter must
all be connected together.

If your three test LEDs are already wired, the program also indicates status:

| LED | Meaning |
| --- | --- |
| Green (`PB9`) | RC522 answered over SPI; no card currently present |
| Green + yellow (`PB9`, `PB10`) | a card/key fob was read |
| Red (`PB12`) | reader/card-communication error, or door left open for 15 seconds |

Every LED must have its own 220–330 Ohm series resistor.

## What the OLED shows

| OLED text | Meaning |
| --- | --- |
| `DOOR CLOSED` / `DOOR OPEN` | current reed-switch state |
| `UK HH:MM` | small UK clock shown at the top-right of every RFID screen |
| `READY` | RC522 is connected and waiting for a card |
| `ACCEPTED` | a card/key fob UID has been read; buzzer beeps and the SG90 unlocks if the door is closed |
| `ERROR` | the RC522 is not responding |

When the door is continuously open for 15 seconds, the red LED takes priority
and the buzzer gives a short warning beep every two seconds. Closing the door
stops the warning.

The UK clock starts from the time configured at the top of `Core/Src/main.c`.
Set these three values immediately before programming the STM32:

```c
#define UK_TIME_START_HOUR      12U
#define UK_TIME_START_MINUTE     0U
#define UK_TIME_START_SECOND     0U
```

It continues counting while powered, but it is not an RTC and will slowly
drift. The ESP32 Wi-Fi time message updates it automatically whenever a valid
message arrives.

### ESP32 automatic UK time

This build uses a **pulse time link**, not UART. ESP32 GPIO4 / `D4` sends one
180 ms LOW synchronisation pulse, followed by six LOW pulses representing
the digits `HHMMSS`. A 10 ms LOW means digit 0, 20 ms means digit 1, through
100 ms for digit 9. STM32 A3 measures the pulse lengths with GPIO interrupts.
This avoids baud rate, framing, and UART timing entirely.

Connect the pulse link with both boards using 3.3 V logic and a shared ground:

| ESP32 connection | STM32F411CEU6 connection |
| --- | --- |
| `GPIO4` / `D4` | `PA3` / `A3` |
| `GND` | `GND` |

The supplied `ESP32_D4_Pulse_Time_Test.ino` sketch sends `12:34:56` every few
seconds for a wiring test. For the real clock, use
`ESP32_D4_Real_UK_Time.ino`: enter only your Wi-Fi name and password in its
two placeholder lines. It obtains UK time through NTP and handles GMT/BST
automatically. A valid frame sets the OLED clock to that time. The fallback
start-time settings above are used only until the first valid pulse frame
arrives.

PA3 also uses the STM32's internal pull-up, which holds the pulse-link idle level
high if the ESP32 is temporarily unpowered or its TX lead is disconnected. No
external pull-up resistor is required for this build. Keep the ESP32 TX and
ground leads short and direct; do not connect PA3 directly to 3.3 V while the
ESP32 TX pin is attached.

### ESP32 transmit pin

Connect ESP32 `GPIO4` / `D4` directly to STM32 `A3`. GPIO4 is a normal 3.3 V
ESP32 output. Do not use `Serial2` in the temporary pulse sender.

## Run the test

1. Import this ZIP using **File → Import → General → Existing Projects into
   Workspace**.
2. Build it, then choose **Run → Debug As → STM32 C/C++ Application**.
3. Press Resume. The OLED should show `READY` and a green LED means the
   reader is communicating.
4. With the magnet fitted, check that the OLED says `DOOR CLOSED`. Move the
   magnet away and confirm it says `DOOR OPEN`, then fit it again.
5. Hold a supplied RC522 card or key fob within about 1–3 cm of the antenna.
   The OLED shows `ACCEPTED`, the yellow LED turns on, and the buzzer plays
   one confirmation sound while the SG90 moves to 180 degrees. Move the
   magnet away to simulate opening the door, then put it back. The servo
   returns to 0 degrees one second later.
6. Leave the magnet away for 15 seconds to check the red LED and periodic
   open-door warning beep.
7. Pause the program and look at `rfid_uid_text` in **Expressions**, or use
   **Live Expressions** while it is running.

Add these variables to Expressions:

* `rfid_reader_present` — should be `1` when wiring is correct
* `rfid_reader_version` — often `0x91`, `0x92`, or a compatible clone value
* `rfid_card_present` — `1` while a tag is being seen
* `rfid_uid_text` — the read UID in the form `12 AB 34 CD`
* `rfid_uid_read_count` — increases whenever a card is read
* `rfid_beep_count` — increases after the single card-detected beep
* `oled_detected` — `1` when the OLED acknowledges over I2C
* `door_is_closed` — `1` for closed and `0` for open (after debounce)
* `door_raw_is_closed` — direct PB1 reading before debounce
* `door_access_pending` — `1` from an accepted card read until the lock relocks
* `door_opened_after_access` — `1` after the door opens during that access
* `door_relock_pending` — `1` during the one-second close-to-lock delay
* `door_open_warning_active` — `1` after the door has been open for 15 seconds
* `door_warning_beep_count` — increases for each periodic open-door warning
* `esp_time_synced` — `1` after STM32 receives a valid pulse time frame
* `esp_time_message_count` — increases once per accepted time frame
* `esp_pulse_sync_count` — increases for every 180 ms synchronisation pulse
* `esp_pulse_last_low_ms` — raw STM32-tick duration of the most recent LOW pulse
* `esp_pulse_sync_low_ms` — raw duration of the 180 ms sync pulse used to calibrate a frame
* `esp_pulse_normalized_ms` — most recent digit pulse after per-frame timing calibration
* `esp_pulse_digit_count` — 0–5 while receiving the six time digits
* `esp_pulse_digits` — the most recently decoded `HHMMSS` digits
* `esp_uart_falling_edge_count` — number of ESP32 D4 LOW pulses seen on A3

This first test reads the common four-byte UIDs used by many RC522 cards and
key fobs. It does not read or change any data stored on the card.

## If it does not work

* `rfid_reader_present = 0` or red LED: first recheck `3V3`, `GND`, `SDA/SS`,
  `SCK`, `MISO`, `MOSI`, and `RST` in that order.
* Use short wires and keep the reader away from the external 5 V wiring.
* `SDA` on an RC522 is the SPI **chip-select**, so it must go to `PA4`, not
  OLED `SDA` / `PB7`.
* If the reader is detected but a tag is not, use the card/key fob supplied
  with the reader and hold it directly over the antenna.
* If the OLED shows `DOOR OPEN` with the magnet fitted, swap
  `DOOR_CLOSED_PIN_STATE` between `GPIO_PIN_RESET` and `GPIO_PIN_SET` as
  described in the reed-sensor section above.

The project is compile-checked for STM32F411CEU6. Hardware results depend on
the individual reader, card, wiring, and 3.3 V supply.

The `LICENSES/` directory contains the upstream ST HAL and CMSIS licences.
