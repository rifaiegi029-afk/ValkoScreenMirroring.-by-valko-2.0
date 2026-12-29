VALKO SCREEN MIRRORING v2.6 — ALL AUDIO MODES

Audio profiles:
1. Game (normal): scrcpy default audio behavior.
2. Game + mic (voice-performance): requests scrcpy --audio-source=voice-performance.
3. PUBG Test A - voice-performance: same source as profile 2, labeled for PUBG testing.
4. PUBG Test B - playback: requests scrcpy --audio-source=playback. This is playback capture and does not promise microphone capture.
5. PUBG Test C - mic voice communication: requests scrcpy --audio-source=mic-voice-communication. This does not promise game playback capture.

Reported device tests:
- voice-performance was reported working for Mobile Legends on a POCO C71.
- PUBG Test B (playback) was reported working for the tested PUBG playback issue.
- It has NOT been confirmed that PUBG teammates' voice is captured by Test B.

Testing procedure:
- Stop the current mirroring session before changing profiles.
- Set Audio = Yes.
- Test one profile at a time.
- Check game audio and teammate voice separately.
- Stop scrcpy before starting another profile.
- Use Game (normal) to return to default behavior.

Technical limitations:
- Android and games can apply audio-capture restrictions or microphone priority policies.
- Playback and microphone sources are different; they are not automatically mixed by these profile names.
- No profile is guaranteed to capture game audio and microphone audio simultaneously on every device.
- Do not run two scrcpy sessions at once.
- This feature does not require root or modification of PUBG.
- Hardware/runtime tests are device-specific. These notes are reports, not a compatibility guarantee.
