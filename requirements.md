# CareGuide AI – Requirements

**Founder & CEO:** G Rajasekhar · 7893725417 · Initial market: Hyderabad, Telangana
**Goal:** An AI-powered healthcare information platform that earns recurring revenue and creates jobs.

## Users
Patients and families searching for hospitals, clinics and medical shops; hospitals and pharmacies who keep listings current.

## Functional requirements (all included in index.html)
| # | Screen / feature | Requirement |
|---|---|---|
| 1 | Welcome | Logo, founder details, value summary |
| 2 | Home | Search hospitals, clinics and pharmacies; category filter; "near me" map links |
| 3 | Hospitals | Timings, specialities, fees, doctor availability, contact, map, last-verified date |
| 4 | Medical shops | Location, timings, contact, services (5 sample slots until verified) |
| 5 | AI assistant | Start and Stop narration in English, Telugu, Hindi; three modes (hospital details, timings only, app features tour); speed; transcript; repeat |
| 6 | Appointments | Request only; status "Requested, not confirmed"; call to confirm; cancel |
| 7 | Offers | Verified offers; proposals shown as "not active" until partner approval |
| 8 | Membership | Basic ₹100 one-time, Monthly ₹200, Yearly ₹1,999; renewal, cancellation, expiry shown |
| 9 | Account | Profile, membership, payment history, support, terms, privacy |
| 10 | Provider dashboard | Passcode-protected editing of hours, fees, availability, phone, offers; stamps verified date |
| 11 | Business & revenue | Revenue streams and an editable monthly revenue/profit estimator |

## Rules
- The AI reads only verified data. Fees and doctor availability stay blank and are announced as "not verified" until a provider confirms them.
- Appointment requests are never shown as confirmed.
- Free plan: search, contact details, 3 AI narrations. Paid plans unlock unlimited narration, appointment requests and offers.
- No medical information is collected.
- Every listing shows its last-verified date.

## Revenue streams
1. Patient memberships (Basic, Monthly, Yearly)
2. Hospital and clinic subscriptions (suggested ₹2,999 / month, to test)
3. Pharmacy subscriptions (suggested ₹999 / month, to test)
4. Featured listings, clearly labelled
5. Offers programme (fee per used offer, agreed with each provider)
6. Booking fees for confirmed visits and health camps, agreed in writing

## Payments (production)
Server creates PhonePe order → customer pays → server verifies status and webhook → membership activates. Keep credentials on the server. Check Google Play billing rules before using PhonePe inside a Play Store app. The prototype simulates payment only.

## Non-functional
One HTML file, no build step, works in Chrome and Edge, responsive, keyboard accessible, light and dark mode, data stored in the browser for the prototype. Telugu and Hindi narration need those voices installed on the device.

## Production stack (next version)
Flutter app, Firebase login and database, secure backend for appointments and payment verification, AI service for narration.
