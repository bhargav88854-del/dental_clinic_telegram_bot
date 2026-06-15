# Dental Clinic Telegram Bot (n8n)

A self-hosted [n8n](https://n8n.io) workflow that runs a dental clinic appointment bot over Telegram.

## Features

- **Book** — `book teeth cleaning tomorrow afternoon` → offers open 30‑min slots, books to Google Calendar
- **View** — `show my appointments` → lists your upcoming bookings
- **Reschedule** — pick an existing appointment → choose a new time from open slots
- **Cancel** — pick an appointment → cancelled
- **FAQ** — timings, address, services, fees, parking
- **Emergency fast‑track** — messages mentioning pain/bleeding/urgent get the clinic phone immediately

Intent detection is a deterministic keyword classifier (no paid LLM). Appointments live in Google Calendar; per‑chat conversation state is kept in n8n workflow static data.

## Stack

- n8n (self‑hosted, Docker)
- Telegram Bot API via a generic Webhook node
- Google Calendar (appointment storage)

## Import

`workflows/dental-clinic-bot.json` is an n8n export. Import it into your own n8n instance, then set up the required credentials:

- **Telegram account** — bot token from [@BotFather](https://t.me/BotFather)
- **Google Calendar account** — OAuth2, with the Calendar API enabled in your Google Cloud project

Credential **values** are not included in the export — only references. You must create your own.

## Configure

After import, fill in the placeholders in the Code/Telegram nodes:

- Clinic phone (Send Emergency node)
- Clinic address, consultation fee, parking (FAQ Answer node)
- Calendar id (currently the author's email) — point it at your own calendar
- Dentist names (`Dr. Sharma`, `Dr. Patel`)
