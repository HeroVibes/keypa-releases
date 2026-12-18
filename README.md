# HVMPS Keypa

Official releases and auto-update feed for **Keypa**, the Windows 11 on-screen keystroke, shortcut, mouse, gamepad, MIDI, screen zoom, vignette, and screen annotation overlay built by **HeroVibes Ltd. / HVMPS (HV Media Production Studios)**.

---

## Downloads

Download the latest installer (`Keypa-win-stable-Setup.exe`) or portable ZIP (`Keypa-win-stable-Portable.zip`) directly from the **Releases** page:

- **Latest Release**: https://github.com/HeroVibes/keypa-releases/releases/latest
- **All Releases (Official & Beta)**: https://github.com/HeroVibes/keypa-releases/releases

> **Windows SmartScreen Note**: Early releases before Microsoft download reputation settles may display the blue *"Windows protected your PC"* SmartScreen prompt. Click **More info** -> **Run anyway**, or verify the downloaded file's SHA-256 hash against the attached `SHA256SUMS.txt` manifest.

### Verifying Checksums (PowerShell)

```powershell
Get-FileHash .\Keypa-win-stable-Setup.exe -Algorithm SHA256
```

Compare the printed hash with the matching entry in `SHA256SUMS.txt` from the same GitHub Release.

---

## What Keypa Does

- **Real-Time Keycap & Shortcut Overlay**: Displays typed letters, words, grouped modifier chords (`Ctrl + Alt + Shift`), mouse clicks, Caps Lock state, and F-keys above every window with customizable fonts, keycap shapes, themes, shadows, and animations.
- **Interactive On-Screen Placement**: Hold `Ctrl + Alt + Shift + Tab` at any time to adjust Keypa's overlay bounds, corner anchors, and edge margins directly on screen.
- **Screen Vignette**: Subtle customizable spotlight/vignette fade tuned to keystroke visibility across multi-monitor setups.
- **Screen Zoom (Pro)**: Smooth, eased, or cut magnification anchored at the cursor with Lock Position, Safe Lock (customizable deadzone boundaries & edge pan), or Follow Cursor modes, plus optional real-time magnification.
- **Screen Annotations (Pro)**: Draw animated rectangles, circles, arrows, freehand strokes, and inline text labels directly over your screen or zoom view, with customizable stroke, glow, drop shadow, dashed/solid lines, and instant `Esc` clear.
- **Gamepad & MIDI Chord Overlays (Pro)**: Live controller button prompts and MIDI piano note / chord detection for creator tutorials and streams.

---

## Licensing & Support

- **HVMPS Store**: https://hvmps.store/products/keypa-pro
- **Website**: https://hvmps.com
- **Support & Contact**: https://hvmps.com/contact | `support@hvmps.com`
- **Security Policy**: See [SECURITY.md](SECURITY.md)
- **License Terms**: Proprietary Software -- see [LICENSE](LICENSE)
