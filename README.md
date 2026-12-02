# EIT Wristband — Output Ideas & Research References

## Wristband-Related Research Papers
* **Tomo (CMU — Zhang & Harrison, 2015):** [Tomo: Wearable, Low-Cost, Electrical Impedance Tomography for Hand Gesture Recognition](https://chrisharrison.net/projects/tomo/tomo.pdf)
  * Foundational 8-electrode EIT wristband paper. Achieved 97% accuracy on gross hand gestures and 87% on thumb-to-finger pinches, while highlighting how camera/OpenCV systems suffer from line-of-sight and compute limits.
* **EITWatch (2026):** [EITWatch: Smartwatch-Integrated Planar Electrical Impedance Tomography](https://arxiv.org/html/2608.29415v2)
  * Recent 8-electrode wrist EIT study hitting 91.4%–92.5% accuracy across 6 macro-gestures and 90.1%–91.5% across 5 micro-gestures + relax.

---

## Output Ideas

### 1. Camera-Free Air Instrument (BLE MIDI)
Instead of using a webcam and OpenCV to track hand movements in the air (which breaks in bad lighting and requires staying in front of a camera), the wristband turns your hand into a wireless musical instrument using the ESP32-S3's built-in Bluetooth.
* **How it works:** Each finger pinch triggers a different note or chord on a laptop synth (Ableton, FL Studio, GarageBand, or a browser synth), and bending your wrist or clenching harder changes the pitch or sound effect in real time.
* **Why it's great:** Needs zero extra hardware and works anywhere—even in the dark or under a desk.
* **References:**
  * ESP32 BLE MIDI Library: https://github.com/max22-/ESP32-BLE-MIDI
  * Wearable ESP32 MIDI Instrument Reference: https://github.com/araa47/esp32_midi_over_ble

### 2. Hand-Controlled Laser Balloon Shooter (Pan-Tilt Gimbal)
A 2-axis servo turret holding a laser pointer, controlled wirelessly by your hand gestures over ESP-NOW (fast, low-latency ESP32-to-ESP32 communication).
* **How it works:** Bending your wrist up/down aims the laser vertically, left/right gestures aim horizontally, and an index pinch fires the laser to pop balloons (or hit light-sensor targets for an indoor-safe demo).
* **Safety note:** Popping balloons requires a higher-power laser (200 mW+), so wavelength-matched laser safety goggles and a matte-black backstop are mandatory. For an indoor expo without goggles, a standard 5 mW laser + photoresistor target gallery works with the exact same hardware.
* **References:**
  * Laser Turret & Transistor Switching Guide: https://www.instructables.com/Arduino-Laser-Turret/
  * Basic 2-Servo Pan-Tilt Setup: https://www.instructables.com/Arduino-Pan-Tilt-Controlled/
### 3. Physical LED Matrix Arcade Games & Music Visualizer for BLE MIDI (ESP-NOW)
A LED grid  wired to a second ESP32 that receives hand gestures wirelessly from the wristband over ESP-NOW. It has zero moving parts and doubles as both a retro arcade screen and a live visual companion to the Air Instrument.
* **How it works:**
  * **Arcade Mode (Pong / Snake):** Bending your wrist up/down moves the paddle or steers the snake, an index pinch starts or pauses, and a fist resets the game. (Stretch goal: map continuous grip force to smooth paddle position.)
  * **Visualizer Mode:** When playing notes on the BLE MIDI Air Instrument, the wristband also sends packets to the LED matrix to trigger reactive color waves and equalizer bars for each finger pinch.
* **Hardware basics:** 16×16 WS2812B LED matrix, a spare ESP32 receiver, a dedicated 5V (5A+) power supply (kept at ~30–40% brightness for safety), a 1000 µF capacitor across power, a 330–470 Ω resistor on the data pin, and a sheet of frosted acrylic/tracing paper in front as a diffuser.
* **Why it's great:** Zero mechanical risk (no servos to jitter or break), super visible from across a room, and immediately proves low-latency gesture tracking.
* **References:**
  * FastLED Library for ESP32: https://github.com/FastLED/FastLED
