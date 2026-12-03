# Laser Zero Target Generator

A single-page, frontend-only tool that generates a **true-scale printable laser
bore-sighting target** on US Letter.

Pick a caliber and factory load (or enter a custom load), set your sight height
and zero distance, and it computes — with a point-mass RK4 ballistic solver using
standard G1/G7 drag tables — where your bore-laser dot should sit relative to the
crosshair at each check distance. Print the target at 100% scale, verify it with
the printed 1-inch calibration square, and bore-sight without burning ammo.

**Live:** https://tomzilla.github.io/laser-zero/

## Features

- Caliber → factory-load picker with manufacturer-published BCs (Hornady, Sierra,
  Federal). Every field stays editable; muzzle velocity is labeled *nominal*
  (test-barrel) — enter your chronographed velocity for best results.
- Computes the bore angle for your zero, the distance where the laser (bore) line
  crosses the sight line, and the signed laser-dot offset (in/cm) at each check
  distance.
- The printed sheet is self-documenting: it prints every input used (load, bullet
  weight, MV, BC + drag model, sight height, zero, check distances, and
  temperature/altitude when non-standard) plus a full instruction block —
  muzzle-referenced distances, the rotation (coaxiality) test, the suppressor
  note, and live-fire confirmation.
- Optional temperature / altitude inputs adjust air density (standard atmosphere
  by default).

## Notes

- All distances are measured **from the muzzle**.
- Drag tables, the CIPM air-density model, PCHIP Cd interpolation, and the drag
  formulation are ported from [py-ballisticcalc](https://pypi.org/project/py-ballisticcalc/).
  Verified against an independent calculation: 6mm ARC, 80 gr ELD-VT at 2,950 fps,
  2.6 in sight height, 100 yd zero → 4.50 MOA bore angle, crossing at 55.2 yd,
  dot −2.13 in at 10 yd, −1.42 in at 25 yd, 2,718 fps remaining at 100 yd.
- A laser zero gets you on paper. Always confirm with live fire.

## Tech

One static `index.html` — vanilla JS, no backend, no build step. Hosted on
GitHub Pages.
