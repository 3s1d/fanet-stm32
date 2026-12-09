# FANET Protocol

- [PHY](#phy)
- [MAC](#mac)
- [Timing and duty cycle](#timing-and-duty-cycle)
- [Types](#types): [0 ACK](#ack-type--0) · [1 Tracking](#tracking-type--1) · [2 Name](#name-type--2) · [3 Message](#message-type--3) · [4 Service](#service-type--4) · [5 Landmarks](#landmarks-type--5) · [6 Remote Configuration](#remote-configuration-type--6) · [7 Ground Tracking](#ground-tracking-type--7) · [8 HW Info (deprecated)](#hw-info-type--8-deprecated) · [9 Thermal](#thermal-type--9) · [A HW Info](#hw-info-type--a)
- [Coordinate formats](#coordinate-formats)
- [Signature](#signature-symmetric)
- [Notes](#notes)
- [Manufacturer IDs](#manufacturer-ids)

## PHY

| | Zone 1: EU (default) | Zone 2: America (South+North), Australia, New Zealand, China, Japan |
|---|---|---|
| Frequency | 868.2 MHz | 920.8 MHz |
| Syncword | 0xF1 (SX1262: 0xF4 0x14) | 0xF1 (SX1262: 0xF4 0x14) |
| Bandwidth | 250 kHz | 500 kHz |
| Spreading Factor | 7 | 7 |
| Header | Explicit, Coding Rate CR 5-8/8 (depending on #neighbors), CRC for payload | Explicit, Coding Rate CR 5-8/8 (depending on #neighbors), CRC for payload |
| Tx Power | 14 dBm | 14 dBm'ish |
| Duty Cycle | <1% | <1% |

### Work in progress: worldwide FANET frequencies

```c
//BoundingBox(float topLat, float btmLat, float rightLon, float leftLon)
const region_t zones[7] =
{
		{
				.name = "US920",
				.mac = {.channel = CH_920_800, .dBm = 15, .bw = BW_500},
				.bb = BoundingBox(deg2rad(90), deg2rad(-90), deg2rad(-30), deg2rad(-169))
		},
		{
				.name = "AU920",
				.mac = {.channel = CH_920_800, .dBm = 15, .bw = BW_500},
				.bb = BoundingBox(deg2rad(-10), deg2rad(-48), deg2rad(179), deg2rad(110))
		},
		{
				.name = "IN866",
				.mac = {.channel = CH_866_200, .dBm = 14, .bw = BW_250},
				.bb = BoundingBox(deg2rad(40), deg2rad(5), deg2rad(89), deg2rad(69))
		},
		{
				.name = "KR923",
				.mac = {.channel = CH_923_200, .dBm = 15, .bw = BW_125},
				.bb = BoundingBox(deg2rad(39), deg2rad(34), deg2rad(130), deg2rad(124))
		},
		{
				.name = "AS920",
				.mac = {.channel = CH_923_200, .dBm = 15, .bw = BW_125},
				.bb = BoundingBox(deg2rad(47), deg2rad(21), deg2rad(146), deg2rad(89))
		},
		{
				.name = "IL918",
				.mac = {.channel = CH_918_500, .dBm = 15, .bw = BW_125},
				.bb = BoundingBox(deg2rad(34), deg2rad(29), deg2rad(36), deg2rad(34))
		},
		{		//default
				.name = "EU868",
				.mac = {.channel = CH_868_200, .dBm = 14, .bw = BW_250},
				.bb = BoundingBox(deg2rad(90), deg2rad(-90), deg2rad(180), deg2rad(-180))
		}
};
```

## MAC

### Header

| Byte | Bit | Field |
|---|---|---|
| 0 | 7 | Extended Header |
| 0 | 6 | Forward |
| 0 | 5-0 | Type |

### Source Address

| Byte | Size | Field |
|---|---|---|
| 1 | 1 byte | Manufacturer |
| 2-3 | 2 byte | Unique ID (Little Endian) |

### Extended Header

Byte 4, only if the Extended Header bit is set.

| Bit | Field | Description |
|---|---|---|
| 7-6 | ACK | 0: none (default)<br>1: requested<br>2: requested (via forward, if received via forward (received forward bit = 0). must be used if forward is set)<br>3: reserved |
| 5 | Cast | 0: Broadcast (default)<br>1: Unicast (adds destination address (8+16bit)) (shall only be forwarded if dest addr in cache and no 'better' retransmission received) |
| 4 | Signature | if 1, add 4 byte |
| 3 | Geo-based Forwarded | prevent any further geo-based forwarding, can be ignored by any none-forwarding instances |
| 2-0 | Reserved | ideas: indicate multicast interest add 16bit addr, emergency |

### Destination Address

Byte 5-7, only if unicast is set.

| Size | Field |
|---|---|
| 1 byte | Manufacturer |
| 2 byte | Unique ID (Little Endian) |

### Signature

Byte 5-8, or byte 8-11 if unicast is set. Only if the signature bit is set.

| Size | Field |
|---|---|
| 4 byte | Signature |

## Timing and duty cycle

Tracking (type 1) and ground tracking (type 7) dominate the airtime of a device. The recommended interval scales with the number of neighbors:

```
interval = floor((#neighbors/10 + 1) * 5s)
```

### Devices that also transmit FLARM and/or ADS-L

The legal limit of 1% duty cycle (EU, 868 MHz) applies to the sum of everything a device transmits in that band, not per protocol. A device that transmits FANET, FLARM and ADS-L can not keep the 5s tracking interval together with full-rate FLARM and ADS-L. To stay within the limit we recommend:

| Protocol | Interval | Airtime per frame (approx.) | Duty cycle (approx.) |
|---|---|---|---|
| FANET tracking / ground tracking (type 1 / 7) | max(7.5s, floor((#neighbors/10 + 1) * 5s)) | 30 ms | 0.40% |
| FLARM | 2s (0.5 Hz) | 5.5 ms | 0.27% |
| ADS-L | 2s (0.5 Hz) airborne, 10s on ground | 5.5 ms | 0.27% |
| **Sum** | | | **0.94%** |

- The 7.5s minimum is only required if FLARM **and** ADS-L are transmitted. With only one of them, the regular 5s minimum still fits (approx. 0.87%).
- The neighbor scaling stays unchanged: as soon as floor((#neighbors/10 + 1) * 5s) exceeds 7.5s (10 or more neighbors), the regular interval applies.
- All other frame types (name, message, service, HW info, thermal, forwarded frames) share the remaining budget. Keep their recommended intervals and enforce the 1% limit over all protocols in the radio driver.

## Types

### ACK (Type = 0)

No payload, must be unicast.

### Tracking (Type = 1)

Recommended interval: `floor((#neighbors/10 + 1) * 5s)`, see [Timing and duty cycle](#timing-and-duty-cycle) for devices that also transmit FLARM / ADS-L.

Note: Done by app layer of the fanet module.

| Byte | Bit | Field | Description |
|---|---|---|---|
| 0-2 | 0-23 | Latitude | Position, Little Endian, 2-Complement ([absolute](#absolute)) |
| 3-5 | 0-23 | Longitude | Position, Little Endian, 2-Complement ([absolute](#absolute)) |
| 6-7 | 15 | Online Tracking | Type field is Little Endian |
| 6-7 | 12-14 | Aircraft Type | 0: Other<br>1: Paraglider<br>2: Hangglider<br>3: Balloon<br>4: Glider<br>5: Powered Aircraft<br>6: Helicopter<br>7: UAV |
| 6-7 | 11 | Altitude Scaling | 1->4x, 0->1x |
| 6-7 | 0-10 | Altitude | in m |
| 8 | 7 | Speed Scaling | 1->5x, 0->1x (max 317.5km/h) |
| 8 | 0-6 | Speed | in 0.5km/h |
| 9 | 7 | Climb Scaling | 1->5x, 0->1x (max +/- 31.5m/s, 2-Complement) |
| 9 | 0-6 | Climb | in 0.1m/s |
| 10 | 0-7 | Heading | in 360/256 deg |
| 11 (optional) | 7 | Turn rate Scaling | 1->4x, 0->1x (max +/- 64deg/s, positive is clock wise, 2-Complement) |
| 11 (optional) | 0-6 | Turn rate | in 0.25deg/s |
| 12 (optional, if used byte 11 is mandatory as well) | 7 | QNE offset Scaling | 1->4x, 0->1x (=QNE-GPS altitude, max +/- 254m, 2-Complement) |
| 12 (optional, if used byte 11 is mandatory as well) | 0-6 | QNE offset | in m |

### Name (Type = 2)

Recommended interval: every 4min.

8bit String (of arbitrary length, \0 termination not required)

### Message (Type = 3)

| Byte | Bit | Field | Description |
|---|---|---|---|
| 0 | 0-7 | Header: Subheader, Subtype (TBD) | 0: Normal Message |
| 1.. | | 8bit String | of arbitrary length |

### Service (Type = 4)

Recommended interval: 40sec.

Byte 0 is the header. Additional payload will be added in order 6 to 1, followed by Extended Header payload 7 to 0 once defined.

| Byte | Bit | Field | Description |
|---|---|---|---|
| 0 | 7 | Internet Gateway | no additional payload required, other than a position |
| 0 | 6 | Temperature | +1byte in 0.5 degree, 2-Complement |
| 0 | 5 | Wind | +3byte: 1byte Heading in 360/256 degree, 1byte speed and 1byte gusts in 0.2km/h (each: bit 7 scale 5x or 1x, bit 0-6) |
| 0 | 4 | Humidity | +1byte: in 0.4% (%rh*10/4) |
| 0 | 3 | Barometric pressure normailized | +2byte: in 10Pa, offset by 430hPa, unsigned little endian (hPa-430)*10 |
| 0 | 2 | Support for Remote Configuration | Advertisement |
| 0 | 1 | State of Charge | +1byte lower 4 bits: 0x00 = 0%, 0x01 = 6.666%, .. 0x0F = 100% |
| 0 | 0 | Extended Header | +1byte directly after byte 0 |
| 1-3 or 2-4 | 0-23 | Latitude | Position, Little Endian, 2-Complement ([absolute](#absolute)) |
| 4-6 or 5-7 | 0-23 | Longitude | Position, Little Endian, 2-Complement ([absolute](#absolute)) |
| ... | | Additional data | according to the sub header order (bit 6 down to 1) |

The position is only mandatory if no additional data will be added. Broadcasting only the gateway/remote-cfg flag doesn't require pos information.

### Landmarks (Type = 5)

- Note: Landmarks are completely independent. Thus the first coordinate in each packet has to be an absolute one. All others are compressed in relation to the one before.
- Note2: Identification/detection shall be done by hashing the whole payload, excluding bytes 0, 1 and, 2 (optional). That way one quietly can change the layer to 'Don't care' and quickly destroy the landmark w/o having to wait for it's relative live span to be exceeded.
- Note3: In case a text has the same postion as the first position of any other landmark then the text is considered to be the label of that landmark.

| Byte | Bit | Field | Description |
|---|---|---|---|
| 0 | 4-7 | Time to live | +1 in 10min (bit 7 scale 6x or 1x, bit 4-6) (0->10min, 1->20min, ..., F->8h) |
| 0 | 0-3 | Subtype | 0: Text<br>1: Line<br>2: Arrow<br>3: Area<br>4: Area Filled<br>5: Circle<br>6: Circle Filled<br>7: 3D Line (suitable for cables)<br>8: 3D Area (suitable for airspaces, filled if starts from GND=0)<br>9: 3D Cylinder (suitable for airspaces, filled if starts from GND=0)<br>10-15: TBD |
| 1 | 7-5 | Reserved | |
| 1 | 4 | Internal wind dependency | +1byte wind sector |
| 1 | 3-0 | Layer | 0: Info<br>1: Warning<br>2: Keep out<br>3: Touch down<br>4: No airspace warn zone (not yet implemented)<br>5-14: TBD<br>15: Don't care |
| 2 (only if internal wind bit is set) | 7-0 | Wind sectors +/-22.5degree | bit 7: NW<br>bit 6: W<br>bit 5: SW<br>bit 4: S<br>bit 3: SE<br>bit 2: E<br>bit 1: NE<br>bit 0: N |
| ... | | n Elements | see below |

Wind sectors: only display the landmark if the internal wind is within one of the advertised sectors. If byte 2 is present but is zero, the landmark gets only displayed in case of no wind.

Elements by subtype:

| Subtype | Elements |
|---|---|
| Text (0) | Position (Absolute) + String (2 Byte aligned, zero-termination is optional) |
| Line/Arrow (1,2) | Position (1st absolute others compressed, see below, minimum 2 elements) |
| Area (filled) (3,4) | Position (1st absolute others compressed, see below, minimum 3 elements) |
| Circle (filled) (5,6) | n times: Position (1st absolute others compressed, see below) + Radius (1Byte in 50m, bit 7 scale 8x or 1x, bit 0-6) |
| 3D Line (7) | n times: Position (1st in packet absolute others compressed, see below) + Altitude (('1Byte signed'+109) * 25m (-127->-450m, 127->5900m)) |
| 3D Area (8) | Altitude bottom, top (each: ('1Byte signed'+109) * 25m (-127->-450m, 127->5900m), only once) + n times: Position (1st absolute others compressed, see below) |
| 3D Cylinder (9) | n times: Position (1st absolute others compressed, see below) + Radius (1Byte in 50m, bit 7 scale 8x or 1x, bit 0-6) + Altitude bottom, top (each: ('1Byte signed'+109) * 25m (-127->-450m, 127->5900m), only once) |

### Remote Configuration (Type = 6)

**NOTE: Do not use, in development!**

- Note: Signature (symmetric) is highly recommended. Skytraxx uses first 4byte of SHA1 + PSK
- Note 2: Each reply feature with a suitable mask shall be played using round robin w/ 30sec intervals followed by a 3min pause.
- Note 3: Empty subtype removes the feature

Byte 0, bit 7-0: Subtype

| Subtype | Description |
|---|---|
| 0 | Acknowledge configuration: Byte [1] subtype of ack |
| 1 | Request. Byte[1] Subtype |
| 2 | Position. Byte [1-6] latitude/longitude, Byte [7] altitude ('1Byte signed'+109) * 25m (-127->-450m, 127->5900m), Byte [8] heading (encoded like in type 1) |
| 3 | Reserved |
| 4..8 | Geofence for Geo-Forwarding: Altitude bottom, top (each: ('1Byte signed'+109) * 25m (-127->-450m, 127->5900m), only once) + n times: Position (1st absolute others compressed, see below) |
| 9..33 | Broadcast Reply feature. Byte[1] Wind Sectors (like in type 5), Byte [2] is type (and forward bit) followed by its payload.<br>Recommendation: 9 for name. First 12 none-volatile, second 12 volatile |

### Ground Tracking (Type = 7)

Recommended interval: `floor((#neighbors/10 + 1) * 5s)`, see [Timing and duty cycle](#timing-and-duty-cycle) for devices that also transmit FLARM / ADS-L.

| Byte | Bit | Field | Description |
|---|---|---|---|
| 0-2 | 0-23 | Latitude | Position, Little Endian, 2-Complement ([absolute](#absolute)) |
| 3-5 | 0-23 | Longitude | Position, Little Endian, 2-Complement ([absolute](#absolute)) |
| 6 | 7-4 | Type | 0: Other<br>1: Walking<br>2: Vehicle<br>3: Bike<br>4: Boot<br>8: Need a ride<br>9: Landed well<br>12: Need technical support<br>13: Need medical help<br>14: Distress call<br>15: Distress call automatically<br>Rest: TBD |
| 6 | 3-1 | TBD | should be set to 0 |
| 6 | 0 | Online Tracking | |

### HW Info (Type = 8) (DEPRECATED)

Recommended interval: very low, every 10min.

| Byte | Bit | Field | Description |
|---|---|---|---|
| 0 | | Instrument / Device Type | Manufacturer Spezific, see below |
| 1-2 | 15 | Firmware Build Date | 0: Release 1: Develop/Experimental Mode |
| 1-2 | 9-14 | Firmware Build Date | Year from 2019 (0 -> 2019, 1 -> 2020, ...) |
| 1-2 | 5-8 | Firmware Build Date | Month (1-12) |
| 1-2 | 0-4 | Firmware Build Date | Day (1-31) |
| ... | | | additional type/manufacturer/version spezific optional data |

Instrument / Device Type:

| Manufacturer | Value | Device |
|---|---|---|
| | 0x00 | Pull request (has to be unicast, no further data) |
| 0x01 (Skytraxx) | 0x01 | Wind station |
| 0x06 (Burnair) | 0x01 | Base station Wifi |
| 0x11 (FANET +) | 0x01 | Skytraxx 3.0 |
| 0x11 (FANET +) | 0x02 | Syltraxx 2.1 |
| 0x11 (FANET +) | 0x03 | Skytraxx Beacon |
| 0x11 (FANET +) | 0x10 | Naviter Oudie 5 |
| 0xFB | 0x01 | Skytraxx WiFi base station |

Optional data, e.g. recomendation / Skytraxx best practice, byte 3-4:

| Bit | Description |
|---|---|
| 15-4 | Uptime in 30sec steps |
| 0-3 | unused (Skytraxx Windstation: number used volatile replay features) |

### Thermal (Type = 9)

Recommended interval: `floor((#neighbors/10 + 1) * 30s)`, if a thermal is detected.

| Byte | Bit | Field | Description |
|---|---|---|---|
| 0-2 | 0-23 | Latitude | Position of thermal, Little Endian, 2-Complement ([absolute](#absolute)) |
| 3-5 | 0-23 | Longitude | Position of thermal, Little Endian, 2-Complement ([absolute](#absolute)) |
| 6-7 | 15 | TBD | leave as 0 (Type field is Little Endian) |
| 6-7 | 14-12 | confidence/quality | 0 = 0%, 7 = 100% |
| 6-7 | 11 | Thermal Altitude Scaling | 1->4x, 0->1x |
| 6-7 | 0-10 | Thermal Altitude | in m |
| 8 | 7 | Avg climb Scaling | 1->5x, 0->1x (max +/- 31.5m/s, 2-Complement, climb of air NOT the paraglider) |
| 8 | 0-6 | Avg climb of thermal | in 0.1m/s |
| 9 | 7 | Avg wind speed Scaling | 1->5x, 0->1x (max 317.5km/h) |
| 9 | 0-6 | Avg wind speed at thermal | in 0.5km/h |
| 10 | 0-7 | Avg wind heading at thermal | in 360/256 deg (attention: 90degree means the wind is coming from east and blowing towards west) |

### HW Info (Type = A)

Replaces type 8.

Recommended interval: very low, every 10min.

Byte 0 is the header. Additional payload will be added in order 6 to 1, followed by Extended Header payload 7 to 0 once defined.

| Byte | Bit | Field | Description |
|---|---|---|---|
| 0 | 7 | Ping-Pong Request | must be unicast and must not contain any data other then subheader, bits in header are considered as requests |
| 0 | 6 | Hardware Subtype + Build Date | mandatory bytes 1-3 |
| 0 | 5 | ICAO address | +3byte address |
| 0 | 4 | Uptime | +2byte, time in minutes |
| 0 | 3 | Rx RSSI | +1byte RSSI+50, +3byte FANET address, example: -30 -> -80dBm, only valid for uni cast requests, reply usually broiadcast |
| 0 | 2-1 | TBD | |
| 0 | 0 | Extended Header | +1byte directly after byte 0 |

Hardware Subtype + Build Date:

| Byte | Bit | Field | Description |
|---|---|---|---|
| 1 | | Instrument / Device Type | Manufacturer Spezific, see below |
| 2-3 | 15 | Firmware Build Date | 0: Release 1: Develop/Experimental Mode |
| 2-3 | 9-14 | Firmware Build Date | Year from 2019 (0 -> 2019, 1 -> 2020, ...) |
| 2-3 | 5-8 | Firmware Build Date | Month (1-12) |
| 2-3 | 0-4 | Firmware Build Date | Day (1-31) |

Instrument / Device Type:

| Manufacturer | Value | Device |
|---|---|---|
| | 0x00 | Pull request (has to be unicast, no further data) |
| 0x01 (Skytraxx) | 0x01 | Wind station |
| 0x06 (Burnair) | 0x01 | Base station Wifi |
| 0x11 (FANET +) | 0x01 | Skytraxx 3.0 |
| 0x11 (FANET +) | 0x02 | Syltraxx 2.1 |
| 0x11 (FANET +) | 0x03 | Skytraxx Beacon |
| 0x11 (FANET +) | 0x04 | Skytraxx 4.0 |
| 0x11 (FANET +) | 0x05 | Skytraxx 5 |
| 0x11 (FANET +) | 0x06 | Skytraxx 5mini |
| 0x11 (FANET +) | 0x07 | Skytraxx SIX |
| 0x11 (FANET +) | 0x10 | Naviter Oudie 5 |
| 0x11 (FANET +) | 0x11 | Naviter Blade |
| 0x11 (FANET +) | 0x12 | Naviter Oudie N |
| 0x11 (FANET +) | 0x20 | Skybean Strato |
| 0xFB | 0x01 | Skytraxx WiFi base station |

## Coordinate Formats

### Compressed

Reference coordinate required.

| Byte | Bit | Field | Description |
|---|---|---|---|
| 0-1 | 0-15 | Latitude | Position, Little Endian, 2-Complement |
| 2-3 | 0-15 | Longitude | Position, Little Endian, 2-Complement |

Details:

```
bit 15		even 0 odd 1 degree
ddeg = (signed 15bit) * value / 2^15
if(round(my_deg) is equal to bit15)
	deg = round(my_deg) + ddeg
else
	find minimum of |round(my_deg)-1 + ddeg - my_lat| and |round(my_lat1)+1 + ddeg - my_lat|
```

- Max allowed distance 1deg -> approx. 111km latitude or longitude@latitude=equator, longitude@latitude=60deg: 55km, longitude@latitude=70deg: 38km (critical)
- Max error <2m
- Note: longitude block-bit could be extended by a further bit in case of lat > +/-60deg, future work...

Sample C code for decompressing:

```c
float fns_buf2coord_compressed(uint16_t *buf, float mycoord)
{
	/* decode buffer */
	bool odd = !!((1<<15) & *buf);
	int16_t sub_deg_int = (*buf&0x7FFF) | (1<<14&*buf)<<1;
	const float sub_deg = sub_deg_int / 32767.0f;


	/* retrieve coordinate */
	float mycood_rounded = roundf(mycoord);
	bool mycoord_isodd = ((int)mycood_rounded) & 1;

	/* target outside our segment. estimate where it is in */
	if(mycoord_isodd != odd)
	{
		/* adjust deg segment */
		const float mysub_deg = mycoord - mycood_rounded;
		if(sub_deg > mysub_deg)
			mycood_rounded--;
		else
			mycood_rounded++;
	}

	return mycood_rounded + sub_deg;
}
```

Sample C code for compressing (note: byte order in stream is low to high):

```c
uint16_t fns_coord2buf_compressed(float ref_deg)
{
	const float deg_round = roundf(ref_deg);
	const bool deg_odd = ((int)deg_round) & 1;
	const float decimal = ref_deg - deg_round;
	int dec_int = (int)(decimal*32767.0f);
	clamp(dec_int, -16383, 16383);

	return ((dec_int&0x7FFF) | (!!deg_odd<<15));
}
```

### Absolute

| Byte | Bit | Field | Description |
|---|---|---|---|
| 0-2 | 0-23 | Latitude | Position, Little Endian, 2-Complement |
| 3-5 | 0-23 | Longitude | Position, Little Endian, 2-Complement |

Details:

```
Latitude = value_lat/93206	\in [-90, +90]
Longitude = value_lon/46603	\in [-180, +180]
```

Note: 32bit floating point is required for direct conversion.

## Signature (symmetric)

Use SHA1 and iterate over pseudo header (first 4 byte: type + source address, were bits 6 and 7 of byte 0 are set to 0), over the payload, and over a pre-shared secret/key.
The first 4 byte of the resulting hash shall be interpreted as 32bit integer and put into the signature field (= normal order due to little endian encoding).

## Notes

Todo:

- address detection, etc...
- as a base station is in rage, do not forward tracking info. only forward tracking info if very little traffic is present...
- forward bit for type 1 should only be set it no inet gateway in in close range

### Version number

We omitted a bit field that shows the protocol version as this would take to much space. The app layer should provide this, if required. (Todo)

### Device ID

- For unregistered Devices/Manufacturers: Set the Manufacturer to 0xFC or 0xFD and choose a random ID between 0x0001 and 0xFFFE. List on the channel if the id is already used.
- 0xFE shall be used for multicast (E.g. competition/group messaging).
- The manufacturers 0x00 and 0xFF as well as the IDs 0x0000 and 0xFFFF are reserved.

## Manufacturer IDs

| ID | Manufacturer |
|---|---|
| 0x00 | [reserved] |
| 0x01 | Skytraxx |
| 0x03 | BitBroker.eu |
| 0x04 | AirWhere |
| 0x05 | Windline |
| 0x06 | Burnair.ch |
| 0x07 | SoftRF |
| 0x08 | GXAircom |
| 0x09 | Airtribune |
| 0x0A | FLARM |
| 0x0B | FlyBeeper |
| 0x0C | Leaf Vario |
| 0x0D | LYNKX |
| 0x0E | Syride |
| 0x0F | FlyBrief |
| 0x10 | alfapilot |
| 0x11 | FANET+ (incl FLARM. Currently Skytraxx, Naviter, and Skybean) |
| 0x12 | XContest |
| ... | |
| 0x20 | XC Tracer |
| ... | |
| 0xBA | Burnair |
| ... | |
| 0xCB | Cloudbuddy |
| ... | |
| 0xDD | [reserved for compatibility issues] |
| 0xDE | [reserved for compatibility issues] |
| 0xDF | [reserved for compatibility issues] |
| ... | |
| 0xE0 | OGN Tracker |
| 0xE4 | 4aviation |
| ... | |
| 0xF0 | [reserved for compatibility issues] |
| ... | |
| 0xFA | Various<br>0x0001-0x00FF: GetroniX<br>0x0100-0x01FF: fliteai |
| 0xFB | Espressif based base stations, address is last 2bytes of MAC |
| 0xFC | Unregistered Devices |
| 0xFD | Unregistered Devices |
| 0xFE | [Multicast] |
| 0xFF | [reserved] |
