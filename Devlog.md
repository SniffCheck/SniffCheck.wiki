# SniffCheck devlog
<a id="top" name="#top"></a>
**[jump to current](#current)**

Working notes from building SniffCheck, a small USB dongle that reads the RF around you(WiFi both bands + BLE) and says, in plain words, whether it looks safe These are the daily notes: what I did, what broke, and what I read to fix it. Newest entry is at the bottom 

---


## May 6, 2026

- Got the T Dongle C5 building and flashing under ESP IDF v5.5: `idf.py set-target esp32c5`, build, flash, and monitor over USB CDC
- Started from the stock `hello_world` and WiFi `scan` examples and stripped them down to the parts I needed, rather than writing the radio bring up from scratch
- Confirmed the ST7735 LCD and the onboard LED come up, using the LilyGO T Dongle C5 pinout

**Reference:** [`examples/get-started/hello_world`](https://github.com/espressif/esp-idf/tree/master/examples/get-started/hello_world), [`examples/wifi/scan`](https://github.com/espressif/esp-idf/tree/master/examples/wifi/scan)

## May 8, 2026

- Retired the old gateway / captive portal stack for good Snapshotted it in git first so it's recoverable, then deleted it, it was too complex for the person this is supposed to be for
- Committed to advisor mode as the actual product: plug in, glance at the LCD, decide whether to connect
- Started on identification depth so "unknown device" turns into a real name, started ingesting BT SIG company IDs, Bluetooth device classes, and the FCC covered device list

**Reference:** [Bluetooth SIG assigned numbers](https://www.bluetooth.com/specifications/assigned-numbers/)

## May 9, 2026

- Fought `-Werror=format-truncation` in `display.c` the compiler kept refusing every `snprintf` that could overflow a screen field Fixed it by bounding every field to the panel width instead of silencing the warning
- Scaled all advisor text to 2x so it's actually readable on the small ST7735
- Reworked the Lite advisor UI for readability now that the text sizing was sane

**Reference:** [snprintf in C](https://www.geeksforgeeks.org/snprintf-c-library/) for the bounded width pattern

## May 13, 2026

- Designed the unified typed identifier index: one structure that holds MAC OUI splits, BT company IDs and UUIDs, the BLE manufacturer data catalog, Apple/Microsoft/Fast Pair subtypes, WPS, WiFi vendor IEs, SSID rules, CDP/LLDP/DHCP fingerprints, and FCC IDs
- Started `gen_eui.py` to build the packed `eui.bin` blob from YAML catalogs, split into typed "kinds" so adding a vendor is a data edit instead of a firmware change
- Pulled the base data from the primary registries rather than copying someone else's table

**Reference:** [IEEE OUI registry](https://standards-oui.ieee.org/), [Bluetooth SIG assigned numbers](https://www.bluetooth.com/specifications/assigned-numbers/)
**AI:** had an assistant help scaffold `gen_eui.py`, the host side blob builder, so it came together fast; I hand tuned the packing format and wrote the sanity asserts myself

## May 15, 2026

- The big rework landed: `eui_db` v3 loading the typed blob, scoring v2(multiplicative trust instead of adding points), and per device detail pages that show why something scored what it did
- Hit a nasty one: `EUI_DB_MAX_SECTIONS` was 32, below the highest kind(51), so the loader ran off the end of the section table and an out of bounds read froze scans Bumped the cap and added a sanity assert suite to `gen_eui.py` so a bad blob now fails at build time instead of on the device
- Also parsed CDP/LLDP TLVs and DHCP options in the sniffer to feed L2/L3 evidence into the score

**Reference:** promiscuous mode IE parsing via [`esp_wifi_set_promiscuous_rx_cb`](https://docs.espressif.com/projects/esp-idf/en/latest/esp32c5/api-reference/network/esp_wifi.html)
**AI:** used an assistant to find the right ESP IDF promiscuous mode calls for IE parsing, and to point me at the PoPETs probe request papers I ended up building the linkability work on

## May 16, 2026

- Fixed a name table truncation bug: `name_off` was a `u16`, but the name table had grown past 64 KB, so any name past that offset wrapped and rendered garbage Widened it to `u32`
- Twin detector was false flagging normal setups, chain SSIDs(same name, many APs) and dual band APs that share a MAC pattern were being called evil twins Exempted both cases with evidence, not an allowlist
- Smoothed the RSSI scoring curve and dropped a "close signal is suspicious" penalty that punished ordinary nearby devices

**Reference:** PoPETs 2021-0042(probe request linkability) for the fingerprinting side

## May 20, 2026

- Enabled the 8 MB PSRAM and moved the five biggest BSS buffers the identifier DB, the score tables, and the BLE tables off internal DRAM with `EXT_RAM_BSS_ATTR` Internal RAM went from crashing mid scan to comfortable
- Left `CONFIG_SPIRAM_IGNORE_NOTFOUND=y` on so a unit without working PSRAM degrades instead of hard faulting at boot

**Reference:** ESP IDF [external RAM / `EXT_RAM_BSS_ATTR`](https://docs.espressif.com/projects/esp-idf/en/latest/esp32c5/api-reference/system/mem_alloc.html)
**AI:** used an assistant to reason about which allocations were landing in internal DRAM vs PSRAM while I was tracking down the out of memory crashes

## May 22, 2026

- Built `seq_analyzer`: it tracks 802.11 sequence numbers per source MAC Because the sequence counter lives in the radio, consecutive numbers showing up across a string of randomized MACs point back to one device
- That lets the tool say "these six random MACs are one phone" instead of inflating a crowd count Added an Adv drill page to show the linked set per radio

**Reference:** PoPETs 2021-0042 for the sequence number linkability method; 802.11 MAC header `seq_ctrl` field

## May 23, 2026

- Had a scare: the chip reports revision v1.0, but the datasheet says only v1.2 supports the HR8 PSRAM I'd just moved everything into Made me doubt the RAM was reliable
- Ran a full 8 MB write/read validation across the whole PSRAM range It passed clean, so I wrote the quirk down and moved on rather than chasing a phantom

**Reference:** ESP32 C5 datasheet(PSRAM revision notes); [esp32.com forums](https://esp32.com/) on static buffers in external RAM

## May 27, 2026

- Added the IE order fingerprint: hashing the ordered list of information element IDs in a frame gives a signature that survives MAC randomization, so two random MACs with the same IE layout are likely one device
- Added ANQP / GAS query leakage observation, another passive signal that ties a client back to itself
- All of this is receive only; nothing probes or pokes

**Reference:** 802.11 information elements and ANQP/802.11u(Passpoint); `frame_parser.c` walks the IE list already

## May 29, 2026

- Froze the JSONL export schema at v1.0.0 and built the capture pipeline behind it: a length prefixed PSRAM ring buffer and a writer that turns live scan state into one JSON line per device
- Built download mode: hold a button, the device stands up its own SoftAP, shows a QR code to join it, and an on device `esp_http_server` hands the capture back as `live.json` No cloud, no cable
- Kept the httpd task stack at 8 KB and tore the AP down cleanly between scans so the radio doesn't get stuck sharing itself

**Reference:** [`examples/protocols/http_server/file_serving`](https://github.com/espressif/esp-idf/tree/master/examples/protocols/http_server/file_serving), ESP IDF [`esp_http_server`](https://docs.espressif.com/projects/esp-idf/en/latest/esp32c5/api-reference/protocols/esp_http_server.html)
**AI:** started the URI handler setup from the IDF example and used an assistant to trim it down to just the endpoints I needed

## May 31, 2026

- Renamed the project from B4YC to SniffCheck across the whole tree New logo, a dog mascot, and verdict badges, and regenerated `eui.bin` with the new magic header so old and new blobs can't be confused
- Made the call on updates: no network OTA Recovery is a USB re flash or the browser web flasher For a device a non technical person owns, that's simpler and there's no phone home path to worry about

**Reference:** ESP IDF [partition tables](https://docs.espressif.com/projects/esp-idf/en/latest/esp32c5/api-guides/partition-tables.html)(weighing A/B OTA vs a single app layout)

## June 3, 2026

- Built the Virtual Pup: XP counters in NVS, a slow leveling curve, and a level up splash It reads scan results through accessors only and never writes back, so it can't affect detection
- Vendored the opendroneid core c decoder and wired up drone Remote ID: ASTM F3411 broadcasts(BLE legacy `0xFFFA` first) decoded for make, serial, and position Receive only
- Added the behavioral Flock camera detector and OUI based WiFi camera detection, surfaced in the UI

**Reference:** [opendroneid core c](https://github.com/opendroneid/opendroneid-core-c)([issue #103](https://github.com/opendroneid/opendroneid-core-c/issues/103) where the decoder tripped me up), ESP IDF [NVS](https://docs.espressif.com/projects/esp-idf/en/latest/esp32c5/api-reference/storage/nvs_flash.html)
**AI:** used an assistant to find the opendroneid reference code and confirm the bit layout I was decoding against

## June 4, 2026

- Unified the Adv navigation grammar so every drill page uses the same button behavior instead of each screen inventing its own
- Wired in the Virtual Pup module files and its splash so the companion rides alongside the scan engine without touching it

**Reference:** the on device UI state machine in `app_main.c`(single scan task, button driven render path)
**AI:** used an assistant to write the little asset generator scripts(`img2rgb565.py`, `gen_logo_assets.sh`) that turn the Suz sprite PNGs into the RGB565 the LCD wants, so I wasn't doing that conversion by hand

## June 6, 2026

- Fixed a mirrored coordinate bug in the drone decode: the longitude field was being read with the wrong signedness, so positions flipped across the meridian Added decode fixtures to `self_test.c`(run with the `selftest` console command) so the drone decode is checked without a real drone flying overhead
- Finished removing redaction: every observed device is captured, shown, and exportable Wrote the data posture down so I stop re deciding it

**Reference:** ASTM F3411 Remote ID coordinate encoding; `self_test.c` decode fixtures

## June 10, 2026

- Built the physical device cluster layer: an evidence model that groups a set of APs and BLE beacons that are really one box, emitting a `device_cluster` record and Adv "LINK" pages
- Used a union find structure for the merge, with an evidence class on every edge so I can see why two things were joined

**Reference:** [union find / disjoint set](https://www.geeksforgeeks.org/introduction-to-disjoint-set-data-structure-or-union-find-algorithm/)
**AI:** talked through, with an assistant, how to keep weak transitive links from chaining unrelated devices into one giant blob which became the corroboration gate the next couple of days

## June 12, 2026

- Reworked the report viewer into a tabbed, filterable dashboard: gold on black theme, sticky nav, per tab device clusters, filtered export, and summary tiles that jump to a tab
- Added an RF corroboration gate to the clustering: same batch routers that happened to share RF timing were merging into one box, so shared timing alone can no longer union two devices it needs corroborating evidence

**Reference:** the exported JSONL opens directly in `tools/capture_viewer/index.html`(no build step, no CDN)
**AI:** the viewer is one HTML file with a pile of plain JS for the tabs and filters; I used an assistant to move faster through that browser code since front end isn't my strong suit

## June 13, 2026

- Widened the passive capture layer: a channel hop settling guard(so frames aren't mis attributed to the wrong channel right after a hop), passive control frame counting, and STA enrichment, which phones talk to which AP, the direction, and RSSI
- Added a gated CSI spike, off by default, to see what channel state information the C5 exposes
- Fixed the enterprise AP false positive: multi channel enterprise APs were being flagged as evil twins

**Reference:** ESP IDF [WiFi CSI](https://docs.espressif.com/projects/esp-idf/en/latest/esp32c5/api-guides/wifi.html#wi-fi-channel-state-information), [espressif/esp csi](https://github.com/espressif/esp-csi); Radiotap and 802.11 control frame types for the parser

## June 17, 2026

- Finished the clustering / matching rework: an evidence class taxonomy on every edge, a union gate so only strong per box evidence merges two devices, and BLE to BLE identity links
- Landed a deterministic self test(`selftest cluster`, 26/0) that proves the merge logic without dragging real devices into the room This was the end of weeks of "don't over merge, don't under merge."
- Extended drone Remote ID decode to pull make and serial from all ASTM bearers, not just the first

**Reference:** `self_test.c` cluster fixtures; ASTM F3411 bearer set

## June 19, 2026

- Vehicle ID: mapped automaker BT SIG company IDs, member UUIDs, digital key SDO UUIDs(CCC / ICCE), and IEEE automaker OUIs to a "vehicle" class Caught and fixed a wrong Tesla company ID that a public list had gotten wrong
- Smart filters in the report: semantic categories(Phones/Cars/Cameras/Wearables), an enterprise vs consumer split, and multi select category chips
- Re vetted the surveillance camera OUI list against IEEE and pruned the false ones(42 prefixes down to 35), splitting high confidence(Flock/ShotSpotter) from weak hints, a couple of Ubiquiti OUIs had been flagging ordinary APs

**Reference:** IEEE MA L registry; Car Connectivity Consortium / ICCE digital key UUIDs

## June 21, 2026

- Pushed the first public demo: created the SniffCheck GitHub repo with a prebuilt merged firmware image plus checksums, set up the GitHub Page, and linked the browser web flasher so someone can flash with no toolchain
- Ran into esp web tools not being able to flash the ESP32 C5, so I switched the Pages site to a vendored WebSerial ESPTool(the Adafruit / Nabu Casa engine), which handles the C5
- Did the license pass: added LICENSE(Apache 2.0), NOTICE, and CREDITS.md, cited the PoPETs and WPES papers, and re derived the OUI / vendor data from IEEE and BT SIG so nothing shipped is a redistributed copy

**Reference:** [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0)
**AI:** used an assistant to help put together the public README and the CREDITS / NOTICE wording, then rewrote it in my own voice and checked every attribution by hand

## June 24, 2026

- Scoped BLE phone identification to what the physics allows: make yes, model only when the device name leaks it Random resolvable addresses tell you almost nothing on their own
- Mapped the Apple "Hey Siri" device class byte to a coarse category(iPhone/iPad/Mac/Watch/HomePod) Cross checked every byte against two agreeing sources before trusting it, and skipped the fields where the sources disagreed rather than guessing
- Added a `phone_model_confidence` field No hardcoded model list, the model comes from the data driven name rules

**Reference:** furiousMAC/continuity `hey_siri.md` and Celosia & Cunche(PoPETs 2020), cross checked; [NordicSemiconductor/bluetooth numbers database](https://github.com/NordicSemiconductor/bluetooth-numbers-database)

## June 26, 2026

- Built out the Dog Park X4 orchestrator in slices: the versioned ESP NOW wire protocol, a Walk channel scheduler, an SSD1677 e ink panel driver with a portrait framebuffer, 7 button input, and a button driven menu UI with a no flash partial refresh
- Kept it as its own separate firmware project so nothing here touches the C5 scanner and its SoftAP

**Reference:** ESP IDF [ESP NOW](https://docs.espressif.com/projects/esp-idf/en/latest/esp32c5/api-reference/network/esp_now.html), SSD1677 controller datasheet, and [Arduino forum](https://forum.arduino.cc/) threads on driving SSD16xx e ink panels

## June 27, 2026

- Hit the fight I'd been dreading: ESP NOW and the download SoftAP both want the radio, and running them together killed the AP Rolled the ESP NOW change back so the demo stayed solid, then reintroduced the orchestrator one slice at a time, testing the AP after each one
- Staged the Dog Park and standalone firmware images together so they flash from the same web flasher
- By now I was building and flashing so many times, and juggling two targets(the C5 scanner and the C3 orchestrator), that I was tired of keeping a terminal open just to up arrow back to the right build commands Wrote `c5_build.sh` and `c3_build.sh`(with an assistant's help) to wrap the whole gen/build/flash/monitor dance into one command per board

**Reference:** ESP IDF [WiFi coexistence](https://docs.espressif.com/projects/esp-idf/en/latest/esp32c5/api-guides/coexist.html) notes
**AI:** leaned on an assistant to reason through why the AP dropped when ESP NOW came up, before deciding to revert and re add in slices

## June 28, 2026

- Landed a batch of environment summary features: a passive crowd density estimate, a law enforcement presence hint, a medical/EMS presence hint, confidence based summary badges, and device type icons on the report cards All confidence bounded, none of them changing the threat score
- Also added deeper laptop identification from name rules and channel activity / PCAP export records
- Added a contributor to the Credits screen and cited the Nordic bluetooth numbers database as the BLE numbers source

**Reference:** [NordicSemiconductor/bluetooth numbers database](https://github.com/NordicSemiconductor/bluetooth-numbers-database)

## July 1, 2026

- Reworked the on device menu navigation into one consistent grammar, redesigned the WebAP dashboard and report into a bolder wireframe style, and added selectable themes
- Widened Adv scan breadth: more sweeps, a full band passive pass, and the 5 GHz DFS channels included receive only
- Added raw count parity so the LCD and the export agree on how many networks and radios were seen, and pushed the schema to 1.29.0

**Reference:** ESP IDF [WiFi driver guide](https://docs.espressif.com/projects/esp-idf/en/latest/esp32c5/api-guides/wifi.html)(scan types, country/DFS)

## July 2, 2026

- Finally root caused the SoftAP flakiness I'd spent way too long convinced it was a WiFi feature problem(TWT / 11ax power save), and it wasn't Bisected the working tree one file group at a time, flashing and testing the AP each step, and it turned out to be the display fill buffer sitting in internal `.bss` and starving the DMA heap the AP needs
- Moved that buffer to PSRAM with `EXT_RAM_BSS_ATTR` and the AP went solid: join, DHCP, dashboard, and report all stable

**Reference:** ESP IDF [heap debugging](https://docs.espressif.com/projects/esp-idf/en/latest/esp32c5/api-reference/system/heap_debug.html)(`heap_caps_*`, internal vs PSRAM)
**AI:** used an assistant to push back on my own TWT theory and to help structure the file by file bisect that found the real cause

## July 3, 2026

- Staged the merged firmware image plus checksums into the web flasher path so someone can flash the release from a browser with no toolchain
- Reworked the viewer to dedupe merged radio clusters(order insensitive member sets) and added quick tabs and an aggregate cluster view
- Did a lot of reading on how wardrivers are built to widen the scan, changed the dwell time across all the channels, and sorted out a country code issue that showed up while testing the DFS channels Still not matching dedicated wardrivers, but good enough for the prototype Started poking at EasyEDA for the eventual custom PCB
- Started organizing these dev notes into a GitHub wiki so the weekly and daily logs live somewhere readable instead of only in the repo

**Reference:** wardriving dwell/channel plan reading(WiGLE, community wardrive builds)
**AI:** used an assistant to help set up the GitHub wiki structure and its navigation(Home page, sidebar, page layout)

<a id="current" name="current"></a>

## July 8, 2026

- finalized the public release of the source code for the firmware and the wiki
- Pushed both to github
- I didn't keep track of getting all my notes all together for my devlog page buuuuut that happened over the past few days. The goal is for everyone to be able to see how things have come about and maybe encourage others to take a stab at diving into a big project

## July 9, 2026

- Chased down "viewer asset missing" screen on the web report. I had an idea it was coming from some edits I made to `report.html` so I started there, used **AI** to take a look at the git history for all my html edits and found where I deleted a tag on accident when I was changing the rf env estimate section. I was able to jsut copy it straight from the diff and add it back and wha-lah..
- Renamed the "Add rescan" button to **Import** and made do what the BYOS does from the dashboard: add a SniffCheck export and it aggregates locally, add in Biscuit, Wigle, Kismet, generic wardrive CSV/JSON/JSONL and it carves it and pipes through SniffChecks so it gets named and categorized, and folds them into the multi-scan view(still wip because we want to add a slider and some MAC ana down the road, for now just a placeholder). Also made that import **additive** — it used to wipe whatever was already captured, now it just adds the imported stuff on top
- Privacy clusters now surface a name or vendor on the card instead of just the MAC, **only if theres something other than a MAC**
- UI: a green/red online-offline dot next to the logo so you know if you're actually connected to the device and made the whole header scroll so there's more room screen space                                                                                              
- Looked into why "Apple, Inc" was false flagging so much. I had a feeling it was leftover from when I was still hardcoding everything so I used AI to list all the hard coded bluetooth sig identifiers(which i thought i got rid of but found an old todo subtask I completely forgot to actually do) *the fix(don't claim Apple for a bare iBeacon)* still not perfect but its getting there. We will probably be working on this for a while.. 
- Pushed a new firmware image w/ checksums and the relevant code edits to keep it open source then typed up this devlog :dancers: I have a intimate love hate relationship with documentation                               
**Reference:** iBeacon uses Bluetooth company ID 0x004C as a fixed prefixnumbers](https://www.bluetooth.com/specifications/assigned-numbers/) for the company-ID table.
**AI:** used an assistant to port the browser viewer and to trace the `Apple-ID` false flagging back through the BLE decode path


<a id="current" name="current"></a>

## July 10, 2026

- Was going through the branches and found some features I didn't merge in the last commit
- Renamed Alerts to Notifications everywhere the user sees the word — tab, tile, dashboard quick tabs, all the copy It was never an alarm system, it's a heads up, and the wording should say so The capture format keeps the `alert` record type so old captures still load
- Updated the schema and fw identifiers across the firmware
- Closed all the c5 branches, just waiting on the s3 to arrive so i can start playing with the ePup ecosystem
**References** Just the private git logs **AI** Used ai to do a quality check across all the schema/fw references


---

<!--
Template for a new entry Add it below the current newest entry, then move the
<a id="current" name="current"></a> anchor up so it sits just above the new one

## Month D, 2026

- what I did
- what broke and how I fixed it

**Reference:** links
-->
