# Chunk 0x000b — capture protocol types (registry)

This document lists every value of chunk **0x000b** (capture protocol type, uint8)
that is assigned today. It supersedes the "Capture protocol types (0x00b)" table of
REV_37: the REV_37 values are unchanged, the new values below were assigned after
REV_37 and are already sent by capture agents and accepted by collectors.

Payload kinds used in the table:

- **raw**: the captured message as seen on the wire (chunk 0x000f, or 0x0010 when
  compressed).
- **JSON**: one UTF-8 JSON document per HEP packet (chunk 0x000f). The IP, port and
  time chunks describe the captured message or the media stream the document is
  about. Chunk 0x0011 (correlation ID) carries the key that ties the document to a
  call or session (for most types the SIP Call-ID; see the notes).

Status: **REV_37** = listed in REV_37; **assigned** = assigned after REV_37 and in
use; **reserved** = number taken, do not reuse; **planned** = number agreed, not
sent yet.

## Registry

| Dec | Hex | Name | Payload | Status | Notes |
|----:|-----|------|---------|--------|-------|
| 0 | 0x00 | reserved | | reserved | |
| 1 | 0x01 | SIP | raw | REV_37 | |
| 2 | 0x02 | XMPP | raw | REV_37 | |
| 3 | 0x03 | SDP | raw | REV_37 | |
| 4 | 0x04 | RTP | raw | REV_37 | |
| 5 | 0x05 | RTCP JSON | JSON | REV_37 | RTCP decoded to JSON. |
| 6 | 0x06 | MGCP | raw | REV_37 | 0x0011 = call correlation ID when known. |
| 7 | 0x07 | MEGACO (H.248) | raw | REV_37 | Text encoding; 0x0011 as for MGCP. |
| 8 | 0x08 | M2UA (SS7/SIGTRAN) | raw | REV_37 | |
| 9 | 0x09 | M3UA (SS7/SIGTRAN) | raw | REV_37 | |
| 10 | 0x0a | IAX | raw | REV_37 | |
| 11 | 0x0b | H.322 | raw | REV_37 | Listed as "H3222" in REV_37. |
| 12 | 0x0c | H.321 | raw | REV_37 | |
| 13 | 0x0d | M2PA | raw | REV_37 | |
| 14–33 | 0x0e–0x21 | — | | unassigned | |
| 34 | 0x22 | RTP full report (MOS) | JSON | REV_37 | Per-stream RTP quality report at the end of the stream. |
| 35 | 0x23 | RTP short report (MOS) | JSON | REV_37 | Periodic per-stream RTP report; MOS may also be in chunk 0x0020. |
| 36 | 0x24 | RTCP full report (MOS) | JSON | assigned | Per-stream report built from RTCP SR/RR/XR, end of stream. |
| 37 | 0x25 | RTCP short report (MOS) | JSON | assigned | Periodic RTCP-based report. |
| 38 | 0x26 | SRTCP notice | JSON | assigned | Encrypted RTCP seen on a stream: addresses and counters only, no quality metrics. |
| 39–40 | 0x27–0x28 | — | | unassigned | |
| 41 | 0x29 | TLS handshake report | JSON | assigned | One TLS handshake: version, cipher suite, SNI, timings, status and alert; no keys. |
| 42–49 | 0x2a–0x31 | — | | unassigned | |
| 50 | 0x32 | SIP JSON | JSON | REV_37 | |
| 51 | 0x33 | reserved | | reserved | |
| 52 | 0x34 | EVENT JSON | JSON | assigned | Generic event document (REV_37: reserved). |
| 53 | 0x35 | DNS JSON | JSON | REV_37 | |
| 54 | 0x36 | ISUP JSON (M3UA) | JSON | REV_37 | One ISUP message; 0x0011 = `min(OPC,DPC):max(OPC,DPC):CIC`. |
| 55 | 0x37 | RTSP JSON | JSON | REV_37 | |
| 56 | 0x38 | DIAMETER JSON | JSON | REV_37 | One Diameter message, AVPs decoded; 0x0011 = session correlation key. |
| 57 | 0x39 | GSM MAP JSON | JSON | REV_37 | TCAP based: GSM MAP and CAMEL/CAP. |
| 58 | 0x3a | RTCP PION | | REV_37 | |
| 59 | 0x3b | reserved | | reserved | |
| 60 | 0x3c | CDR | JSON | REV_37 | Call or registration record, one per leg/transaction; also CDRs taken from RADIUS Accounting. 0x0011 = call correlation ID. |
| 61 | 0x3d | Verto | JSON | REV_37 | |
| 62–70 | 0x3e–0x46 | — | | unassigned | |
| 71 | 0x47 | Agent statistics | JSON | assigned | Periodic capture agent counters (packets, drops, queues, per socket). |
| 72–99 | 0x48–0x63 | — | | unassigned | |
| 100 | 0x64 | LOG | JSON / text | assigned | Logs and syslog; also RTP event (RFC 4733) DTMF reports. |
| 101 | 0x65 | Keyword spotting | JSON | assigned | Speech keyword hit on a call's audio. |
| 102 | 0x66 | Alarm / event | JSON | assigned | Detector events: media alarms (tones, silence, one-way audio, SSRC change, ...), call quality, SIP fraud. `STYPE` names the family, `DETECTOR` the event. |
| 103 | 0x67 | Key export | JSON | assigned | SRTP SDES keys and IPsec ESP SAs, one key per packet. **Secret material**: collectors must not log it or store it with ordinary data. |
| 104 | 0x68 | 5G SBI | JSON | assigned | HTTP/2 between 5G network functions (N5, N7, Nchf, ...), one request or response per packet. |
| 105 | 0x69 | GTPv2-C | JSON | assigned | EPC control plane (S11, S5/S8); 0x0011 = `<IMSI>-<default EBI>`. |
| 106 | 0x6a | PFCP | JSON | assigned | N4 / Sx; 0x0011 = `<CP IP>-<CP SEID>`. |
| 107 | 0x6b | NGAP | JSON | assigned | N2 (SCTP PPID 60); 0x0011 = `<AMF IP>-<AMF-UE-NGAP-ID>`. |
| 108 | 0x6c | S1AP | JSON | assigned | S1-MME (SCTP PPID 18); 0x0011 = `<MME IP>-<MME-UE-S1AP-ID>`. |
| 109 | 0x6d | GTPv1-C | JSON | assigned | Gn / Gp; 0x0011 = `<IMSI>-<primary NSAPI>`. |
| 110 | 0x6e | RANAP | JSON | assigned | Iu-CS / Iu-PS over SCCP (SSN 142) or SUA. |
| 111 | 0x6f | BSSAP | JSON | assigned | A interface: BSSMAP and DTAP over SCCP (SSN 254) or SUA. |
| 112 | 0x70 | BICC | JSON | assigned | Q.1902 over MTP3 SI 13; ISUP-like document, 0x0011 as for ISUP (32-bit CIC). |
| 113 | 0x71 | MSRP | JSON | planned | RFC 4975 messages; not sent yet. |
| 114–199 | 0x72–0xc7 | — | | unassigned | Assigned by the HEP project on request (issue tracker). |
| 200–254 | 0xc8–0xfe | private / experimental | | private | Never assigned; meaning is local to an implementation. |
| 255 | 0xff | extended | | reserved | The protocol type is in generic chunk 0x003f (uint16), see below. |

## Extended protocol type (chunk 0x003f)

Chunk 0x000b is a uint8 and 47 of its values are taken. When a type does not
fit, the sender sets 0x000b to **0xff** and puts the type into generic chunk
**0x003f** (uint16, network byte order):

- 0–255: same meaning as in 0x000b (a sender MUST NOT use them in 0x003f unless
  0x000b holds the same value);
- 256–65279: assigned by the HEP project;
- 65280–65535: private use.

Receivers that know 0x003f MUST use it instead of 0x000b. Older receivers see
protocol type 0xff, an unknown type, and keep the packet as received. This
mirrors the capture agent ID pair 0x000c / 0x003e.

## Rules for JSON types

- A collector that does not know a type SHOULD store the packet as-is (keyed by
  type number) instead of dropping it.
- Signalling JSON types (54, 56, 57, 104–112) carry the decoded message plus a flat
  `corr` object with the identifiers a collector needs to tie it to a subscriber
  or call (IMSI, MSISDN, UE IP, session IDs, ...). Unknown values are kept as hex.
- Types 102 and 101 share one layout: upper-case keys, `STYPE` (source/family),
  `TYPE` or `DETECTOR` (what fired), `CORRELATION_ID`, `REPORT_TS` (ms),
  `SRC_IP`/`SRC_PORT`/`DST_IP`/`DST_PORT`.
- Type 103 MUST only be sent over an encrypted transport (TLS) to a collector that
  is meant to hold keys.

# Chunk 0x0028 — event type values

Chunk **0x0028** (uint16) marks a packet that belongs to a call the collector must
keep. It is set on the SIP INVITE that starts the call.

| Value | Event | Notes |
|------:|-------|-------|
| 0 | none | Same as an absent chunk. |
| 1 | Recording | The call is recorded (for example by a recording rule). |
| 2 | Recording LI | The call matched a lawful interception target. |

Collectors SHOULD treat 1 and 2 alike for keeping the call. Some older agents send
1 for interception too, so a collector MUST NOT assume that 1 means "not LI".
