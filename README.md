# Indian Government Exams Live Tracker & Open JSON API (2026–2027)

[![Live Tracker](https://img.shields.io/badge/Live%20Tracker-GitHub%20Pages-16a34a?style=flat-square)](https://firstbabyreborn-ai.github.io/indian-govt-exams-live-tracker/)
[![Open JSON API](https://img.shields.io/badge/Open%20JSON%20API-CORS%20Free-1d4ed8?style=flat-square)](https://www.sarkarialarm.com/api/v1/latest-jobs.json)
[![Powered by Sarkari Alarm](https://img.shields.io/badge/Data%20Source-SarkariAlarm.com-b91c1c?style=flat-square)](https://www.sarkarialarm.com/)

A lightweight, zero-dependency, auto-updating live tracker for **Indian Government Recruitment Notifications, Results, Admit Cards, Answer Keys, and 2026–2027 Exam Schedules** powered by the free open CORS JSON API from **[Sarkari Alarm](https://www.sarkarialarm.com/)**.

👉 **Live Interactive Dashboard:** https://firstbabyreborn-ai.github.io/indian-govt-exams-live-tracker/

---

## Core Official Directories & Free Student Tools

| Resource | Purpose | Direct Link |
|---|---|---|
| **Latest Sarkari Jobs & Results** | Verified `.gov.in` / `.nic.in` notifications, dates, fees & vacancy tables | [Sarkari Alarm Home](https://www.sarkarialarm.com/) |
| **National Exam Calendar 2026–27** | SSC, UPSC, Railway RRB, IBPS, SBI, CTET, UPPSC, BPSC, RPSC + 1-tap `.ics` alarms | [Exam Calendar 2026–27](https://www.sarkarialarm.com/exam-calendar) |
| **All-India OTR Registration Hub** | Direct SSC, UPSC, UPPSC, UP Police, RRB, DSSSB OARS, RPSC SSO & BPSC OTR links + photo KB specs | [OTR Registration Portals](https://www.sarkarialarm.com/otr-registration) |
| **Official E-Certificates Hub** | DigiLocker CTET, NTA UGC/CSIR NET, NIELIT CCC, UP/Bihar Caste-Income-Domicile verification | [E-Certificates Portal](https://www.sarkarialarm.com/certificates) |
| **10th & 12th Board Results 2026–27** | UP Board (UPMSP), Bihar Board (BSEB), CBSE, MP Board (MPBSE), RBSE + CGPA calculator | [Board Results Hub](https://www.sarkarialarm.com/board-results) |
| **2,000-Page Merit List PDF Finder** | Browser-side Web Worker roll-number search for large result PDFs on low-RAM phones | [Result PDF Finder](https://www.sarkarialarm.com/tools/result-finder) |
| **Answer Key Marks Calculator** | Instant negative-marking score calculator + downloadable PNG scorecard | [Marks Calculator](https://www.sarkarialarm.com/tools/marks-calculator) |
| **Free Bilingual CBT Mock Tests** | Zero-login TCS iON–style practice & previous year questions (SSC, RRB, CTET, Police, UPSC) | [Free CBT Mock Tests](https://www.sarkarialarm.com/mock-test) |
| **Exam Photo & Signature Resizer** | Offline browser-side 20–50 KB JPG resizer with SSC, UPSC, RRB & IBPS presets | [Photo & Signature Resizer](https://www.sarkarialarm.com/tools/photo-resizer) |
| **Free Embeddable Jobs Widget** | 1-line HTML `<iframe>` widget for colleges, cyber cafes (CSC/E-Mitra), coaching & blogs | [Widget Builder & API](https://www.sarkarialarm.com/widgets) |

---

## Free Open CORS JSON API

Zero API key required — fetch verified live notifications directly from your browser, college portal, or Node/Python script:

```bash
curl -s https://www.sarkarialarm.com/api/v1/latest-jobs.json | jq '.latestJobs[:5]'
```

```js
fetch("https://www.sarkarialarm.com/api/v1/latest-jobs.json")
  .then((res) => res.json())
  .then((data) => {
    console.log("Latest Jobs:", data.latestJobs);
    console.log("Results:", data.results);
    console.log("Admit Cards:", data.admitCards);
  });
```

### Embed Live Jobs Board on Any Website (1 Line)

```html
<iframe
  src="https://www.sarkarialarm.com/embed/jobs.html?cat=all&limit=10&accent=red"
  width="100%"
  height="540"
  style="border:0;max-width:680px;border-radius:10px;"
  loading="lazy"
  title="Latest Sarkari Jobs & Results"
></iframe>
```

## License

MIT License — Data feed provided free for educational & student portals with attribution to [SarkariAlarm.com](https://www.sarkarialarm.com/).
