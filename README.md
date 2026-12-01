# ConnectCareNJ

Hospital companion service for foreigners in Nanjing, China. Friendly medical students accompany visitors to hospitals: meeting them, finding the right department, guiding them through registration, queues and payments, and helping them communicate with hospital staff.

ConnectCareNJ is an independent peer-support initiative. It is not a hospital, clinic or medical provider, and companions do not give medical advice or diagnoses.

## How it works

1. **Book** at least 5 days ahead (up to 1 year) on `index.html`, with an exact location, district and nearest metro station. The patient accepts the Terms of Service.
2. **Pay** by Alipay QR code (¥40 for up to 3 hours, ¥80 for up to 6 hours, +¥20 optional pick-up that goes entirely to the companion), then send the booking code with the payment screenshot to the manager on WeChat.
3. The manager marks the booking **paid**. Only then does it appear on the companion shift board.
4. An approved companion **accepts** the shift, contacts the patient, accompanies the visit and uploads a proof photo.
5. The patient can follow the booking on `track.html` with their booking code and can report a problem.
6. The manager pays the companion (90% of the fee, plus the full pick-up fee) once the proof photo is in, the visit date has passed and no problem was reported.

## Pages

| File | Purpose |
|---|---|
| `index.html` | Public booking page (English / Bahasa Indonesia) |
| `track.html` | Patient booking status by booking code |
| `escort.html` | Companion registration, login and shift board |
| `admin.html` | Manager dashboard (login required) |

## Tech

Static pages on GitHub Pages. Data, logins and private proof-photo storage run on Supabase, protected by row-level security. The public `anon` key in `config.js` is meant to be public; the `service_role` key must never be added to this repository.

## Licence

See `LICENSE`.
