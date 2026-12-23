# Radtel RT-950 Pro Ferrite code plug: UK repeaters and scanner frequencies

![Radio](https://img.shields.io/badge/radio-Radtel%20RT--950%20Pro-24572f)
![Firmware](https://img.shields.io/badge/firmware-Ferrite-a33a22)
![Channels](https://img.shields.io/badge/channels-1877-1f1f1c)
![Zones](https://img.shields.io/badge/zones-40-1f1f1c)
![SOTA waypoints](https://img.shields.io/badge/SOTA%20waypoints-1624-24572f)
![Format](https://img.shields.io/badge/format-CHIRP%20CSV-c9c7b8)
![Licence](https://img.shields.io/badge/licence-MIT-c9c7b8)

This is a UK code plug (codeplug) for the Radtel RT-950 Pro handheld running
[Ferrite](https://ferritefw.dev/) firmware. It has every analogue FM repeater
and gateway in the UK on 2 m and 70 cm, plus simplex, APRS and satellite
channels. It's also a UK scanner frequency list, with airband, military air,
marine VHF, PMR446, CB, business radio, paging and search and rescue.

The channels come as CHIRP CSV files. Ferrite Console imports them directly,
and [CHIRP](https://chirpmyradio.com/) can open them to program other radios.
A waypoints file holds the SOTA summits of the UK, the Isle of Man and the
Channel Islands. With it, the radio's GPS points you to the nearest summit
without a phone signal.

## What's in it

The repeater zones carry each repeater's position, so Ferrite can sort them by
distance wherever you are in the UK.

### Amateur radio zones

| Zone | Channels | What it is |
| --- | ---: | --- |
| UK 2m Rptrs | 147 | Every analogue FM 2 m repeater in the UK, with position |
| UK 70cm Rptrs 1 and 2 | 151 + 151 | The same for 70 cm (a zone holds 256 at most) |
| UK Gateways | 224 | Simplex internet gateways on 2 m and 70 cm |
| UK 10m 6m 4m | 59 | Repeaters and gateways on the low bands, to listen to |
| 2m Simplex | 30 | V16 to V45 in order, with the old S names after; calling is V40 |
| 70cm Simplex | 9 | The 25 kHz U channels in order, with the old SU names after; calling is U280 |
| Emcomm | 22 | Emergency comms and community event channels |
| Ham Activity | 10 | SSTV, ATV talkback, packet and ad-hoc repeater channels |
| APRS | 5 | 144.800, 433.800, the IARU Region 1 432.500 and the two ISS frequencies |
| Satellites | 10 | FM satellites and the ISS, with the Region 1 crew voice uplink |
| 10m 6m 4m FM | 32 | Calling, simplex and repeater channels, and the 4 m channel grid |
| 23cm FM RX | 27 | Repeater outputs and simplex, receive only |
| HF Beacons | 11 | The international beacon network and UK 10 m beacons |
| HF 60m | 17 | The UK 5 MHz channels |
| HF Ham | 35 | QRP, slow Morse, SSTV, emergency and GB2RS frequencies |
| EU 70cm Rpt | 137 | IARU Region 1 70 cm repeater channels: 1.6 MHz, 7.6 MHz and the French system |

### UK scanner frequencies

| Zone | Channels | What it is |
| --- | ---: | --- |
| PMR446 | 16 | Receive only |
| LPD433 | 69 | Receive only |
| CB | 80 | The 40 UK and 40 CEPT channels, receive only |
| Air Common | 24 | Emergency, VOLMET, London Information, gliding and other sporting channels |
| Mil Air Common | 6 | Guard, NATO common and refuelling frequencies |
| HF Time Volmet | 15 | Time signals and VOLMET |
| HF Aero | 32 | Shanwick, search and rescue, military HF |
| HF Oddities | 15 | The Buzzer and friends, coastguard broadcasts, German maritime weather |
| Shortwave B26 | 21 | English broadcasts to Europe, winter 2026-27 |
| HF Marine | 39 | Distress and safety voice, DSC, NAVTEX, safety text, weather fax and ship-to-ship channels |
| Decoders | 10 | Channels for the POCSAG, AIS, DSC and ACARS decoders |
| Paging | 24 | National and hospital pager frequencies, for the POCSAG decoder |
| BR Simple UK | 19 | The Business Radio Simple UK channels used at events, farms and venues |
| BR Suppliers | 54 | Business Radio Suppliers Light: dealer and hire repeater pairs and single frequencies |
| Licence Exempt | 26 | Baby monitors and toys, push to talk, telemetry, VHF radio mics, social alarms |
| Marine VHF | 57 | The international maritime VHF plan plus the UK M1 and M2 channels, in channel order |
| Search Rescue | 25 | Mountain rescue, coastguard land teams, Scottish land SAR, RNLI shore and air SAR |
| Fireground | 8 | The national fire service incident-ground channels, receive only |
| Swanwick Mil | 14 | Military radar service outside controlled airspace, every sector on VHF and UHF |
| National ATC | 104 | Every London Control, Scottish Control and Information, Western Radar and Shanwick frequency |
| FRS GMRS | 22 | US Family Radio Service channels, receive only |
| EU Licence Free | 106 | Licence-free channels in Germany, Sweden, Norway and Finland, receive only |
| SRD 868 | 14 | LoRaWAN, Meshtastic, Sigfox, Z-Wave and smart meter channels, receive only |

## Files

| File | Contents |
| --- | --- |
| `zones/*.csv` | One CHIRP CSV per zone. The file name is the zone name. |
| `rt950_all_merge.csv` | Every channel in one file. The Comment column names the zone. |
| `zone_order.txt` | The zone names, in order. |
| `zone_settings.csv` | Suggested zone settings to type into Console's zone editor. |
| `range_presets.csv` | Band scans to type into Console's Range presets tab. |
| `channel_notes.csv` | A note for every channel. |
| `sota-uk-waypoints-dec2026.json` | The SOTA summits as a Console waypoints file. |
| `sota_uk_waypoints.csv` | The same summits with full names, for reading. |

## Loading the channels

Use [Ferrite Console](https://console.ferritefw.dev/). You can load every
zone or only the ones you want.

1. Back up the radio first with **File > Back up everything**.
2. For each file in `zones/` you want, use **File > Import CHIRP / RepeaterBook**
   and choose **Add them in a new zone**. Check the zone name the dialog offers.
3. Check the notes Console shows for any row it skipped or changed.
4. Press **Write**. Nothing reaches the radio until you do.

Each zone file stands on its own, so you can import any mix of them. For
2 m and 70 cm only, import these five files:

- `UK_2m_Rptrs.csv`
- `UK_70cm_Rptrs_1.csv` and `UK_70cm_Rptrs_2.csv`
- `2m_Simplex.csv` and `70cm_Simplex.csv`

Add `UK_Gateways.csv` too if you use internet gateways.

### Loading everything in one go

`rt950_all_merge.csv` holds every channel at a fixed memory number. Create
every zone in `zone_order.txt` on the Zones tab first. Then import the file
with **Merge by number**. It's all or nothing. Any row whose zone you haven't
created lands in a zone called CHIRP.

### After import

- Turn on **By distance** for the UK repeater and gateway zones (see `zone_settings.csv`).
- Tick the APRS option on the `APRS 144.800` channel if you want decode there.
- Load satellites from Console's Satellites page to get Doppler correction.
- Add your own local airfields and broadcast stations from Console's library.

## Using the files with CHIRP and other radios

Each file in `zones/` is a standard CHIRP CSV. You can open it in CHIRP and
copy the channels to another radio, such as a Baofeng, Quansheng, Yaesu or
Icom handheld. CHIRP refuses any channel your radio can't store. On a 2 m and
70 cm handheld, that means HF, airband and military UHF.

Channel names are up to 16 characters, and many radios show fewer. Radios
that can't receive AM will play airband channels badly or not at all. Repeater
positions and the waypoints file are for Ferrite only.

## Summit waypoints

Use **File > Open**, pick `sota-uk-waypoints-dec2026.json`, then **Write** on
the waypoints page. Each name is the summit reference plus as much of the
summit name as fits in 16 characters.

> [!WARNING]
> Opening this file replaces the radio's waypoint list. Waypoints not in the
> file are deleted.

## Things to know

- **Airband channels use the true carrier.** Channel 135.480 becomes
  135.47500 in NAM mode.
- **SSB and CW need the radio's SSB support** (MENU096). Without it those
  channels play as AM.
- **HF channels don't scan.** Anything below 18 MHz opens HF mode instead.
- **10 m and 6 m repeaters are listen only.** Ferrite refuses a repeater shift
  on any channel below 64 MHz. Each one sits on its output frequency, with the
  input in its notes.
- **Some zones are receive only.** These are PMR446, LPD433, CB, FRS, EU
  licence-free, 868 MHz, paging, licence-exempt devices, fireground, airband,
  military air, 4 m, 23 cm and all HF rows.
- **868 MHz devices send data.** You'll hear LoRa and the rest as bursts and
  chirps. The radio doesn't decode them.
- **UHF radio mics are a band scan.** They have no fixed channels, so
  `range_presets.csv` covers 863 to 865 MHz and channel 38 (606 to 614 MHz).
- **Suppliers Light repeaters** receive the base and transmit on the mobile side.
- **Fireground channels are often quiet.** They're the analogue handheld
  channels of the national fire service plan. Brigades use them at incidents,
  and some may not use them at all.
- **National ATC channels are named by frequency.** The UK AIP (Aeronautical
  Information Publication) lists area control frequencies without sector names.
- **Some mountain rescue channels may be silent.** Teams in Scotland moved to
  DMR in 2019, and others may have done the same.
- **Marine channels follow the international plan.** Duplex channels receive
  the coast station and transmit on the ship side, 4.6 MHz lower. Ch70, 75 and
  76 carry only DSC and AIS data, so the zone leaves them out.
- **The Shortwave B26 zone expires** on 27 March 2027.
- **Repeater details change.** Check a repeater before you rely on it.

Offered as is, with no warranty. You're responsible for transmitting within
your licence.

73, Richard M1HAX.
