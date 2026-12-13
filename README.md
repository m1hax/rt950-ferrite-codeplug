# Ferrite HT code plug for United Kingdom operators

![Radio](https://img.shields.io/badge/radio-Radtel%20RT--950%20Pro-24572f)
![Firmware](https://img.shields.io/badge/firmware-Ferrite-a33a22)
![Channels](https://img.shields.io/badge/channels-1877-1f1f1c)
![Zones](https://img.shields.io/badge/zones-40-1f1f1c)
![SOTA waypoints](https://img.shields.io/badge/SOTA%20waypoints-1624-24572f)
![Format](https://img.shields.io/badge/format-CHIRP%20CSV-c9c7b8)
![Licence](https://img.shields.io/badge/licence-MIT-c9c7b8)

A channel set for the Radtel RT-950 Pro running [Ferrite](https://ferritefw.dev/)
firmware, covering the whole UK. It comes as CHIRP CSV files that Ferrite
Console imports directly, plus the SOTA summits of the UK, the Isle of Man and
the Channel Islands as a waypoints file.

## What is in it

| Zone | Channels | What it is |
| --- | ---: | --- |
| UK 2m Rptrs | 147 | Every analogue FM 2 m repeater in the UK, with position |
| UK 70cm Rptrs 1 and 2 | 151 + 151 | The same for 70 cm (a zone holds 256 at most) |
| UK Gateways | 224 | Simplex internet gateways on 2 m and 70 cm |
| UK 10m 6m 4m | 59 | Repeaters and gateways on the low bands, to listen to |
| 2m Simplex | 30 | V16 to V45, with the old S names; V40 calling first |
| 70cm Simplex | 9 | The 25 kHz U channels with the old SU names; U280 calling first |
| Emcomm | 22 | Emergency comms and community event channels |
| Ham Activity | 10 | SSTV, ATV talkback, packet and ad-hoc repeater channels |
| APRS | 5 | 144.800, 433.800, the IARU Region 1 432.500 and the two ISS frequencies |
| Satellites | 10 | FM satellites and the ISS, with the Region 1 crew voice uplink |
| 10m 6m 4m FM | 32 | Calling, simplex and repeater channels, and the 4 m channel grid |
| 23cm FM RX | 27 | Repeater outputs and simplex, receive only |
| PMR446 | 16 | Receive only |
| LPD433 | 69 | Receive only |
| CB | 80 | The 40 UK and 40 CEPT channels, receive only |
| Air Common | 24 | Emergency, VOLMET, London Information, gliding and other sporting channels |
| Mil Air Common | 6 | Guard, NATO common and refuelling frequencies |
| HF Beacons | 11 | The international beacon network and UK 10 m beacons |
| HF Time Volmet | 15 | Time signals and VOLMET |
| HF 60m | 17 | The UK 5 MHz channels |
| HF Ham | 35 | QRP, slow Morse, SSTV, emergency and GB2RS frequencies |
| HF Aero | 32 | Shanwick, search and rescue, military HF |
| HF Oddities | 15 | The Buzzer and friends, coastguard broadcasts, German maritime weather |
| Shortwave B26 | 21 | English broadcasts to Europe, winter 2026-27 |
| HF Marine | 39 | Distress and safety voice, DSC, NAVTEX, safety text, weather fax and ship-to-ship channels |
| Decoders | 10 | Channels for the POCSAG, AIS, DSC and ACARS decoders |
| Paging | 24 | National and hospital pager frequencies, for the POCSAG decoder |
| BR Simple UK | 19 | The Business Radio Simple UK channels used at events, farms and venues |
| BR Suppliers | 54 | Business Radio Suppliers Light: dealer and hire repeater pairs and single frequencies |
| Licence Exempt | 26 | Baby monitors and toys, push to talk, telemetry, VHF radio mics, social alarms |
| Marine VHF | 57 | The international maritime VHF plan plus the UK M1 and M2 channels, Ch16 first |
| Search Rescue | 25 | Mountain rescue, coastguard land teams, Scottish land SAR, RNLI shore and air SAR |
| Fireground | 8 | The national fire service incident-ground channels, receive only |
| Swanwick Mil | 14 | Military radar service outside controlled airspace, every sector on VHF and UHF |
| National ATC | 104 | Every London Control, Scottish Control and Information, Western Radar and Shanwick frequency |
| FRS GMRS | 22 | US Family Radio Service channels, receive only |
| EU Licence Free | 106 | Licence-free channels in Germany, Sweden, Norway and Finland, receive only |
| EU 70cm Rpt | 137 | IARU Region 1 70 cm repeater channels: 1.6 MHz, 7.6 MHz and the French system |
| SRD 868 | 14 | LoRaWAN, Meshtastic, Sigfox, Z-Wave and smart meter channels, receive only |

## Files

| File | Contents |
| --- | --- |
| `zones/*.csv` | One CHIRP CSV per zone. The file name is the zone name. |
| `rt950_all_merge.csv` | Every channel in one file; the Comment column names the zone. |
| `zone_order.txt` | The zone names, in order. |
| `zone_settings.csv` | Suggested zone settings to type into Console's zone editor. |
| `range_presets.csv` | Band scans to type into Console's Range presets tab. |
| `channel_notes.csv` | A note for every channel. |
| `sota-uk-waypoints-dec2026.json` | UK SOTA summits as a Console waypoints file. |
| `sota_uk_waypoints.csv` | The same summits with full names, for reading. |

## Loading the channels

Use [Ferrite Console](https://console.ferritefw.dev/).

1. Back up the radio first: **File > Back up everything**.
2. For each file in `zones/`, use **File > Import CHIRP / RepeaterBook** and
   choose **Add them in a new zone**. Check the zone name the dialog offers.
3. Check the notes Console shows for any row it skipped or changed.
4. Press **Write**. Nothing reaches the radio until you do.

Alternatively, create every zone in `zone_order.txt` on the Zones tab first,
then import `rt950_all_merge.csv` with **Merge by number**. Rows whose zone
does not exist all land in a zone called CHIRP.

### After import

- Turn on **By distance** for the UK repeater and gateway zones (see `zone_settings.csv`).
- Tick the APRS option on the `APRS 144.800` channel if you want decode there.
- Load satellites from Console's Satellites page; that gives Doppler correction.
- Add your own local airfields and broadcast stations from Console's library.

## Summit waypoints

Use **File > Open**, pick `sota-uk-waypoints-dec2026.json`, then **Write** on
the waypoints page. Each name is the summit reference plus as much of the
summit name as fits in 16 characters.

> [!WARNING]
> Opening this file replaces the radio's waypoint list. Waypoints not in the
> file are deleted.

## Things to know

- **Airband is stored as the true carrier.** Channel 135.480 is stored as
  135.47500 in NAM mode.
- **SSB and CW need the radio's SSB support** (MENU096). Without it those
  channels play as AM.
- **HF channels do not scan.** Anything below 18 MHz opens HF mode.
- **10 m and 6 m repeaters are listen only.** Ferrite refuses a repeater shift
  on any channel below 64 MHz, so they are stored on the output frequency with
  the input in the notes.
- **Receive only:** PMR446, LPD433, CB, FRS, EU licence-free, 868 MHz, paging, licence-exempt devices, fireground, airband, military air, 4 m, 23 cm and all HF rows.
- **868 MHz devices send data.** LoRa and the rest are heard as bursts and
  chirps; the radio does not decode them.
- **UHF radio mics are a band scan.** The 863-865 MHz and channel 38
  (606-614 MHz) mics have no fixed channels, so they are in `range_presets.csv`.
- **Suppliers Light repeaters** receive the base and transmit on the mobile side.
- **Fireground channels are often quiet.** They are the analogue handheld
  channels of the national fire service plan; brigades use them on scene, if
  at all.
- **National ATC is named by channel.** The AIP lists the area control
  frequencies without sector names, so each is named by its channel.
- **Some mountain rescue channels may be silent.** Teams in Scotland moved to
  DMR in 2019, and others may have done the same.
- **Marine channels follow the international plan.** Duplex channels receive
  the coast station and transmit on the ship side, 4.6 MHz lower. Ch70 (DSC)
  and 75/76 (long-range AIS) carry no voice, so they are left out.
- **The Shortwave B26 zone expires** on 27 March 2027.
- **Repeater details change.** Check one before relying on it.

Offered as is, with no warranty. You are responsible for transmitting within
your licence.

73, Richard M1HAX.
