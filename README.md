<p align="center">
  <img src="assets/portfolio-image.png" alt="AI Voice Receptionist for a Dental Clinic: website, voice agent, Make.com automation, Google Sheets and Gmail" width="100%">
</p>

# AI Voice Receptionist for a Dental Clinic

A 24/7 voice receptionist for a private dental clinic. Callers book by voice, the booking is saved to Google Sheets, and a confirmation email goes out automatically.

**Video demo:** [Watch the walkthrough on Loom](https://www.loom.com/share/a134114b96064c4babdaf47f4efa50eb)
**Case study:** [Case-Study.pdf](case-study/Case-Study.pdf)

## What it does

- Answers questions about treatments, prices and opening hours from approved clinic facts only
- Takes a booking by voice: treatment, day, time, name, and an email or phone number
- Reads details back, then sends the request. It never says an appointment is confirmed
- Saves the booking to Google Sheets and emails the caller a confirmation

## How it works

`Website` > `Vapi voice agent` > `booking tool (webhook)` > `Make.com` > `Google Sheets` + `Gmail`

## Tech stack

| Tool | Role |
|---|---|
| Vapi | Voice agent: speech-to-text, conversation, voice, booking tool |
| GPT-4o mini | Language model behind the agent |
| Make.com | Automation: webhook, filter, save row, send email |
| Google Sheets | Booking records |
| Gmail | Confirmation email to the caller |
| HTML, CSS, JavaScript | Clinic website in `website/` with the voice button (Vapi Web SDK) |

## Repository

```
website/                                Website source code
  index.html                            Clinic website with the voice button
  images/                               Website photos
assets/portfolio-image.png              Project overview image
case-study/Case-Study.pdf               2-page case study with flowcharts
make/aurelle-booking-blueprint.json     Make.com scenario blueprint
vercel.json                             Hosting config (serves the website folder)
```

## Import the Make.com scenario

1. In Make, create a new scenario, open the menu, and choose **Import Blueprint**.
2. Select `make/aurelle-booking-blueprint.json`.
3. Create your own custom webhook, then reconnect Google Sheets and Gmail.
4. In the **Config** module, set `SPREADSHEET_ID` and `SHEET_NAME`.
5. Use the webhook URL in your Vapi booking tool and in the website form.

The sheet needs these columns in row 1: Received, Name, Email, Phone, Treatment, Preferred date, Preferred time, Source.

## Note

Portfolio project. Clinic details and sample bookings are illustrative.

Built by Muhammad Mohsin, AI Automation Engineer.
