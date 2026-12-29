# Repository maintenance notes

## Project identity
- Name: Screen Mirroring by Valko Gaming
- Current documented package line: v2.6 beta
- Main purpose: Android USB mirroring to Windows with audio-source testing and WIN/LOSE overlay tools.

## Before publishing a package
- Remove tokens, passwords, private keys, personal files, and local machine paths.
- Keep third-party license and notice files with their corresponding binaries.
- Do not claim an EXE is ready unless the EXE is included and tested.
- Do not describe PUBG Test B (playback) as microphone capture.
- Clearly label unverified device behavior as experimental.

## Manual test checklist
- [ ] Windows detects the phone through ADB.
- [ ] scrcpy opens and displays the phone.
- [ ] Each audio profile is tested separately.
- [ ] WIN / LOSE / RESET shortcuts work without skipped counts.
- [ ] Composite preview displays the mirror and overlay together.
- [ ] Mirillis Action records the intended single window.
- [ ] Build scripts complete on a clean Windows setup.

## Licensing
No project-level license is granted for original Valko code at this time. Third-party components retain their upstream terms.
