Freqency: 		432999 kHz 

Modulation: 	FSK

Bitrate: 		625 bps

Deviation: 		2 kHz

Preamble:  		0xAA 0xAA 0xAA		(3bytes)

Sync word:		0x2D 0x64  			(2 bytes)


Packet format:
----------------
Preamble (1010...)					3 bytes

Sync word (Network ID)				2 bytes

Message data						61 bytes

Optional 2-bytes CRC checksum		2 bytes




Payload format:
----------------
$$CCCCCCC,iii,hhmmss,(+/-)xxxx.xxx,(+/-)xxxxx.xxx,aaaaa,eeee,ooo,rrr,

Segment				Description
------------------------------------
$$					START bytes

CCCCCC				callsign

iii					Message ID*

hhmmss				GPS time (UTC) (hh-hours, mm-minutes, ss-seconds)

(+/-)xxxx.xxx		latitude (NMEA format)

(+/-)xxxxx.xxx		longitude (NMEA format)

aaaaa				altitude (m)

eeee				external temperature (*10 °C -> eee.e°C)

ooo					OBC module temperature (*10 °C -> ooo°C)

rrr					COM module temperature (*10 °C -> rrr°C)


Example:

$$HA3PL__,033,090333,+4728.402,+01903.659,00129,0221,045,004,