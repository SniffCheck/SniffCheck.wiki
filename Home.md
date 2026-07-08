# SniffCheck devlog

Working notes from building SniffCheck, a small USB dongle that reads the RF around you(WiFi both bands + BLE) and tells you, in plain words, whether it looks safe

The goal was something a non technical person could plug in and read without me standing there translating

These are working notes: what I did, what broke, and what I read to fix it A good bit of the firmware started as copy paste from the ESP IDF examples, trimmed down I also used AI to find reference code and to dig up fixes and articles online

- **[Devlog](Devlog)** the daily log, newest entry at the bottom
- **[Important Links](Important Links)** links worth checking out IMHO..

## Hardware

LilyGO T Dongle C5(ESP32 C5): dual band WiFi 6, BLE 6.0, 16 MB flash, 8 MB PSRAM, small ST7735 LCD Built with ESP IDF
