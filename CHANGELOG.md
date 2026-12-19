# Changelog

## [0.2.0]

- **The streams are set in one place: a system no longer has streams of its own.** A system's streams (set on
  its card) replaced the plugin's for that system. Now every stream is in the plugin's settings, and one for a
  single system names it in **System**; destinations to keep apart are another copy of the plugin (Trunk
  Recorder Pro's plugin copies). **If a system had streams of its own, add them to the plugin's streams with
  that system's short name in System**: the recorder's log names each setting it no longer offers, with
  **Remove** on the plugin's card.
- Built with trunk-recorder-plugin 0.24.0 (plugin API 2): needs Trunk Recorder Pro 0.8.0 or later; for an
  older one, use 0.1.9. What it sends is unchanged. (It takes no concluded calls, so there are none to report on.)

## [0.1.9]

- Built with trunk-recorder-plugin 0.20.0, so it keeps working when a later recorder adds a kind of system,
  a reason or a mode it doesn't know. Needs Trunk Recorder Pro newer than v0.5.3. What it sends is unchanged.

## [0.1.8]

- Built with trunk-recorder-plugin 0.19.0: needs Trunk Recorder Pro newer than v0.5.3. What it sends is unchanged.

## [0.1.7]

- Audio packets with JSON now carry `patched_talkgroup_tags` (the call's own talkgroup's tag, then those of the
  talkgroups patched with it; none when no tag is known), as Trunk Recorder's simplestream can, so a receiver that
  names a transmission by them needs no call start packets. A call start's list now has every patched talkgroup's tag,
  not only the call's own.
- `src` and `src_tag` (the radio talking, and its name, from the call's sources) follow the call as it's updated,
  as Trunk Recorder's simplestream does, instead of staying as they were when the call started. `src_tag` was
  always empty before.
- Built with trunk-recorder-plugin 0.15.1, which names the talkgroups patched with a call (`CallInfo.patched`).

## [0.1.5]

- Built with trunk-recorder-plugin 0.5.0, for Trunk Recorder Pro v0.2.0: systems are numbered
  from 0 there, conventional ones too, and the call record names every field the recorder writes.

## [0.1.4]

- A system's sites: Trunk Recorder Pro now has systems with several sites, and
  a call heard on more than one starts and ends once, its live audio coming
  from whichever site's copy has it. Audio from a copy that wasn't the one
  that started now still finds its call (its patched talkgroups, radio and
  frequency), also when that first copy wasn't recorded.
- Built with trunk-recorder-plugin 0.4.0.

## [0.1.3]

- A system can have streams of its own (the recorder's per-system override of the streams); they carry only its audio, and the recorder-wide streams no longer carry it.
- Built with trunk-recorder-plugin 0.3.0.

## [0.1.1]

- A stream's system is chosen from a menu of the recorder's systems, and follows a system when it's renamed.
- Built with trunk-recorder-plugin 0.1.1.

## [0.1.0]

- Streams recording calls' audio over UDP or TCP in Trunk Recorder's
  simplestream packet formats: plain audio, talkgroup first, or JSON first,
  with optional call start and end packets.
- Streams by talkgroup (including calls patched with it) and system.
- Reconnects TCP streams that break; drops audio rather than falling behind.
- Reads Trunk Recorder's settings, including `address`, `port` and `useTCP`.
