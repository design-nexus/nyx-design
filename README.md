# Ascendant Design 1.0

Component lab and design-system source for Ascendant.

## Open the lab

```bash
# from this directory
xdg-open index.html
# or serve locally
python3 -m http.server 8765
```

Then open `http://localhost:8765/`.

## Layout

| Path | Role |
|------|------|
| `index.html` | Components |
| `overlays.html` | Menus, dialogs, toasts, system notifications, OSDs |
| `biometrics.html` | Auth overlays — face, fingerprint, security key, password |
| `mockups/settings/` | Settings app mockup (After polish) — start at `index.html` |
| `assets/face-id.png` | Face ID mark from [Flaticon](https://www.flaticon.com/free-icon/face-id_7124494) |
| `css/mock.css` | Design tokens + components |
| `css/biometrics.css` | Auth overlay styles |
| `css/design-lab.css` | Lab page chrome only |
| `js/shell.js` | Lab interactivity (toggles, chips, choices) |
