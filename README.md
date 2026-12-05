# Air Travel in 🇱🇰 Sri Lanka (lk_air_travel)

![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--05_12:37:15-green)

![Flight Map](images/flight_map.png)

## Introduction

This repository provides automated tracking of inbound flight schedules to Colombo's Bandaranaike International Airport (CMB). Flight data is fetched from the official airport website and updated daily via GitHub Actions.

**Data Source:** <https://www.airport.lk>

**Note on Multi-Leg Flights:** For flights that make intermediate stops before arriving in Colombo (e.g., a flight from Dubai stopping in Male), the origin airport is recorded as the last stop before Colombo (Male), not the initial departure point (Dubai). This reflects the actual boarding location for the final leg to Colombo.

Each flight record includes:
- Flight number and airline
- Aircraft type
- Arrival time (Sri Lanka timezone)
- Origin airport with country and coordinates

### Example Flight Data

```json
{
  "flight_no": "MH179",
  "airline": "Malaysia Airlines",
  "aircraft_type": "B737",
  "arrival_time": "2026-12-06 23:35",
  "airport_name": "Kuala Lumpur",
  "country_name": "Malaysia"
}
```

## Summary Statistics

**Scheduled flights for the week: 2026-11-30 to 2026-12-06**

- **675** total flights
- **49** origins
- **29** countries
- **34** airlines

## Airlines

| # | Airline | Flights/Week |
|---:|---------|-------------:|
| 1 | Srilankan Airlines | 251 |
| 2 | Indigo Airlines | 61 |
| 3 | Qatar Airways | 35 |
| 4 | Fits Air | 31 |
| 5 | Fly Dubai | 28 |
| 6 | Air India | 28 |
| 7 | Emirates | 28 |
| 8 | Etihad Airways | 27 |
| 9 | Air Arabia | 20 |
| 10 | Air Asia Berhad | 14 |
| 11 | Kuwait Airways | 11 |
| 12 | Turkish Airlines | 11 |
| 13 | Gulf Air | 10 |
| 14 | China Eastern | 10 |
| 15 | Viet Jet | 10 |
| 16 | Malaysia Airlines | 10 |
| 17 | Thai Airways | 7 |
| 18 | Jazeera Airways | 7 |
| 19 | Salam Air | 7 |
| 20 | Air China | 7 |
| 21 | THAI AIR ASIA | 7 |
| 22 | Cathay Pacific | 7 |
| 23 | Singapore Airlines | 7 |
| 24 | Enter Air | 6 |
| 25 | Chongqing Airlines | 6 |
| 26 | Air Arabia Abu Dhabi | 5 |
| 27 | Batik Air | 4 |
| 28 | Vietnam Airlines | 3 |
| 29 | Air Astana | 3 |
| 30 | Edelweiss Air | 3 |
| 31 | British Airways | 3 |
| 32 | Jet Star Asia | 3 |
| 33 | Aeroflot | 3 |
| 34 | Air Seychelles | 2 |

## Countries

| # | Country | Destinations | Flights/Week |
|---:|---------|-------------:|-------------:|
| 1 | 🇮🇳 India | 10 | 189 |
| 2 | 🇦🇪 United Arab Emirates | 3 | 107 |
| 3 | 🇲🇻 Maldives | 2 | 63 |
| 4 | 🇶🇦 Qatar | 1 | 42 |
| 5 | 🇲🇾 Malaysia | 1 | 40 |
| 6 | 🇹🇭 Thailand | 1 | 28 |
| 7 | 🇰🇼 Kuwait | 1 | 25 |
| 8 | 🇨🇳 China | 5 | 24 |
| 9 | 🇸🇬 Singapore | 1 | 18 |
| 10 | 🇦🇺 Australia | 2 | 17 |
| 11 | 🇸🇦 Saudi Arabia | 2 | 14 |
| 12 | 🇬🇧 United Kingdom | 2 | 12 |
| 13 | 🇧🇩 Bangladesh | 1 | 12 |
| 14 | 🇹🇷 Turkey | 1 | 11 |
| 15 | 🇻🇳 Vietnam | 1 | 10 |
| 16 | 🇵🇰 Pakistan | 2 | 8 |
| 17 | 🇴🇲 Oman | 1 | 7 |
| 18 | 🇮🇩 Indonesia | 1 | 7 |
| 19 | 🇭🇰 Hong Kong | 1 | 7 |
| 20 | 🏳️ Unknown | 1 | 6 |
| 21 | 🇩🇪 Germany | 1 | 4 |
| 22 | 🇳🇵 Nepal | 1 | 4 |
| 23 | 🇯🇵 Japan | 1 | 4 |
| 24 | 🇫🇷 France | 1 | 3 |
| 25 | 🇰🇿 Kazakhstan | 1 | 3 |
| 26 | 🇨🇭 Switzerland | 1 | 3 |
| 27 | 🇷🇺 Russia | 1 | 3 |
| 28 | 🇸🇨 Seychelles | 1 | 2 |
| 29 | 🇰🇷 South Korea | 1 | 2 |

## Inbound Locations

| # | Country | Origin | Flights/Week |
|---:|---------|--------|-------------:|
| 1 | 🇲🇻 Maldives | Male | 60 |
| 2 | 🇦🇪 United Arab Emirates | Dubai | 55 |
| 3 | 🇮🇳 India | Chennai | 55 |
| 4 | 🇶🇦 Qatar | Doha | 42 |
| 5 | 🇮🇳 India | Delhi | 42 |
| 6 | 🇲🇾 Malaysia | Kuala Lumpur | 40 |
| 7 | 🇦🇪 United Arab Emirates | Abu Dhabi | 32 |
| 8 | 🇹🇭 Thailand | Bangkok | 28 |
| 9 | 🇮🇳 India | Mumbai | 28 |
| 10 | 🇰🇼 Kuwait | Kuwait | 25 |
| 11 | 🇮🇳 India | Bangalore | 24 |
| 12 | 🇦🇪 United Arab Emirates | Sharjah | 20 |
| 13 | 🇸🇬 Singapore | Singapore | 18 |
| 14 | 🇦🇺 Australia | Melbourne | 13 |
| 15 | 🇧🇩 Bangladesh | Dhaka | 12 |
| 16 | 🇹🇷 Turkey | Istanbul | 11 |
| 17 | 🇮🇳 India | Hyderabad Intl | 11 |
| 18 | 🇻🇳 Vietnam | Ho Chi Minh Intl | 10 |
| 19 | 🇬🇧 United Kingdom | London-Heathrow | 9 |
| 20 | 🇮🇳 India | Tiruchchirapalli | 8 |
| 21 | 🇴🇲 Oman | Muscat | 7 |
| 22 | 🇸🇦 Saudi Arabia | Dammam | 7 |
| 23 | 🇸🇦 Saudi Arabia | Riyadh | 7 |
| 24 | 🇮🇳 India | Madurai | 7 |
| 25 | 🇮🇳 India | Cochin | 7 |
| 26 | 🇮🇩 Indonesia | Jakarta | 7 |
| 27 | 🇨🇳 China | Shanghai | 7 |
| 28 | 🇨🇳 China | Chengdu Tianfu | 7 |
| 29 | 🇭🇰 Hong Kong | Hong Kong | 7 |
| 30 | 🏳️ Unknown | Heydar Aliyev Intl Airport | 6 |
| 31 | 🇩🇪 Germany | Frankfurt Airport | 4 |
| 32 | 🇵🇰 Pakistan | Karachi | 4 |
| 33 | 🇮🇳 India | Trivandrum | 4 |
| 34 | 🇳🇵 Nepal | Kathmandu | 4 |
| 35 | 🇵🇰 Pakistan | Lahore | 4 |
| 36 | 🇨🇳 China | Guangzhou Baiyun | 4 |
| 37 | 🇯🇵 Japan | Narita | 4 |
| 38 | 🇦🇺 Australia | Sydney Airport | 4 |
| 39 | 🇫🇷 France | Paris Charles de Gaulle Airport | 3 |
| 40 | 🇮🇳 India | Ahmedabad Intl | 3 |
| 41 | 🇰🇿 Kazakhstan | Almaty International Airport | 3 |
| 42 | 🇨🇭 Switzerland | Zurich | 3 |
| 43 | 🇬🇧 United Kingdom | Gatwick Airport | 3 |
| 44 | 🇨🇳 China | Chongqing | 3 |
| 45 | 🇲🇻 Maldives | Gan Intl | 3 |
| 46 | 🇨🇳 China | Kunming | 3 |
| 47 | 🇷🇺 Russia | Sheremetyevo | 3 |
| 48 | 🇸🇨 Seychelles | Seychelles | 2 |
| 49 | 🇰🇷 South Korea | Incheon | 2 |

---

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
