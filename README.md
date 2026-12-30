# FPV Drone Simulator

A browser-based FPV (first-person view) drone flight simulator inspired by the front-line FPV footage of recent conflicts. **One HTML file, no build step, no game engine.** It uses its own small software 3D renderer on a 2D canvas.

**▶ Play:** https://pwrpl3.github.io/fpv-drone-simulator/

> 🇹🇷 Türkçe açıklama aşağıda.

## Features

- **Quadcopter physics:** thrust, gravity, quadratic drag, wind gusts, battery sag
- **Flight modes:** `ANGLE` (self-levelling) and `ACRO` (rate mode with expo)
- **Analog FPV video:** noise, tearing, scanlines and vignette. The signal degrades with distance, low altitude and "EW zones", and the drone hits **failsafe** when the link drops.
- **Betaflight-style OSD:** voltage, battery, LQ/RSSI, altitude, speed, throttle, flight timer and a home arrow
- **Front-line style training range:** trench lines, shell craters, tree lines, a ruined village and 8 generic vehicle targets (some of them move)
- **Impact sequence:** "NO SIGNAL" static, then a grayscale observer-drone camera with explosion and smoke particles
- **Stats:** sorties, kills and accuracy
- **Chase camera** with a visible 7" quad model, plus an optional joke "Meme Kopter" skin 🚁
- **Input:** keyboard, gamepad, or a USB RC transmitter in joystick mode (Mode 2)

## Controls

| Key | Action |
|---|---|
| `W` / `S` | Throttle up/down (`Shift` = faster, `X` = cut) |
| `A` / `D` | Yaw |
| `↑` / `↓` | Pitch |
| `←` / `→` | Roll |
| `Space` | Arm / disarm (throttle must be low) |
| `E` | Angle ↔ Acro |
| `C` | FPV ↔ chase camera |
| `[` / `]` | FPV camera uptilt |
| `T` | Target markers |
| `M` | Meme Kopter skin |
| `R` / `N` | New drone / reset mission |

Gamepad / RC: left stick = throttle + yaw, right stick = pitch + roll, button A = arm, Y = new drone.

**Tip:** in Angle mode, about 43% throttle holds a hover.

## Run locally

Open `index.html` in any modern browser. The only external resource is the Tailwind CDN, used for page styling.

## Disclaimer

This is a hobby/game simulator for entertainment and FPV piloting practice. Its physics are simplified and not validated, and it contains no real-world munition, targeting or guidance modelling. It is **not** a military training tool.

## License

[MIT](LICENSE)

---

## 🇹🇷 Türkçe

Tarayıcıda çalışan FPV drone simülatörü. Tek bir HTML dosyası, kurulum gerektirmez. **Oyna:** https://pwrpl3.github.io/fpv-drone-simulator/

**Özellikler:**
- **Uçuş:** Angle/Acro modları, rüzgâr ve batarya
- **Görüntü ve ekran:** analog video efektleri, sinyal kaybı ve failsafe, Betaflight tarzı ekran bilgileri (OSD)
- **Saha:** siperler, kraterler, ağaç hatları ve köy bulunan bir eğitim sahası; 8 hedef araç
- **Çarpma:** "NO SIGNAL" ekranının ardından gözlem kamerası
- **Ekstralar:** takip kamerası ve "Meme Kopter" görünümü
- **Kumanda:** gamepad ve RC kumanda desteği

Kontroller yukarıdaki tabloda. Bu proje eğlence ve hobi amaçlıdır, askeri bir eğitim aracı değildir.
