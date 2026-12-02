# EIT-WRISTBAND
EIT Wristband – Output Ideas & References

Wristband Related Research Papers

Tomo (CMU – Zhang & Harrison): Tomo Paper (PDF)

The main 8-electrode EIT wristband paper. It gets around 97% accuracy on big hand gestures and 87% on finger pinches. It also points out why camera-based (OpenCV) tracking fails when there is bad lighting or no clear line of sight.

EITWatch (Sept 2026): arXiv:2608.29415

A recent 8-electrode wrist EIT study that gets over 90% accuracy on both big hand gestures (6 classes) and small finger gestures (5 classes + relax).

Output Ideas

1. Camera-Free Air Instrument (BLE MIDI)

Instead of using a webcam and OpenCV to track hands for playing virtual instruments, we use the wristband directly. Because it works through the wrist, it doesn't care about bad lighting or being in front of a camera.

How it works: The ESP32-S3 acts as a wireless Bluetooth MIDI controller connected to a laptop running any music app (like Ableton, FL Studio, or a free browser synth).

Controls: Different finger pinches play different notes or chords, and bending your wrist or clenching harder changes the pitch or volume.

Why it's good: Needs zero extra hardware, works reliably, and is super fun for people to try out.

References:

max22-/ESP32-BLE-MIDI (GitHub) – Main library to make the ESP32-S3 work as a Bluetooth MIDI device.

araa47/esp32_midi_over_ble (GitHub) – Example of a wearable ESP32 instrument streaming gestures over Bluetooth.

2. Hand-Controlled Laser Balloon Shooter (Pan-Tilt Gimbal)

A physical 2-axis laser turret that you aim and fire just by moving your hand.

How it works: The wristband's ESP32-S3 sends commands wirelessly (using ESP-NOW for very low delay) to a second ESP32 mounted on a small 2-servo pan-tilt stand holding a laser.

Controls: Bending your wrist up/down aims the pitch, side gestures aim left/right, and an index pinch fires the laser.

Safety Note: Popping dark balloons needs a high-power laser (200 mW–500 mW+), so we must use proper laser safety goggles and a matte-black backstop. For safe indoor demos, we can swap in a standard 5 mW laser and shoot at light-sensor (LDR) targets instead.

References:

Arduino Laser Turret (Instructables) – Shows how to wire a 2-servo turret, switch the laser safely with a transistor, and power the servos properly.

Arduino Pan Tilt Controlled (Instructables) – Simple 2-servo bracket setup and angle control code
