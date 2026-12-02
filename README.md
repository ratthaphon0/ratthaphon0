<h1><img src="./assets/profile-cover.webp" width="1320" alt="Ratthaphon Khan — Backend, Flutter &amp; Applied AI"></h1>

<p>
  <picture>
    <source media="(prefers-reduced-motion: reduce)" srcset="./assets/sensors-to-apps-static.png">
    <img src="./assets/sensors-to-apps.svg" width="420" alt="From sensors to apps">
  </picture>
</p>

**I build backend services and Flutter apps, often for projects that start with a camera or sensor.**

I study Digital Science and Technology at Kasetsart University, Sriracha Campus (**3.90/4.00**). I’m seeking a Backend / Software Engineering Co-op.

<p>
  <a href="https://ratthaphon0.github.io/"><img src="./assets/buttons/portfolio.png" width="217" height="44" alt="Portfolio · View work"></a>
  <a href="https://www.linkedin.com/in/ratthaphon-khan-176577371/"><img src="./assets/buttons/linkedin.png" width="191" height="44" alt="LinkedIn · Connect"></a>
  <a href="https://github.com/ratthaphon0?tab=repositories"><img src="./assets/buttons/public-repositories.png" width="209" height="44" alt="GitHub · Repositories"></a>
</p>

## Selected work

### AFD-Care

**Fall detection and caregiver alerts**

<img src="./assets/afd-system.webp" width="1100" alt="AFD-Care dashboard showing cameras and fall alerts">

I connected the event-processing services and built the fall detection pipeline and Flutter app for this team prototype. A caregiver can open an alert, check the camera and look back at earlier events.

<p>
  <a href="https://ratthaphon0.github.io/#afd-care"><img src="./assets/buttons/afd-case-study.png" width="217" height="44" alt="AFD-Care · Case study"></a>
</p>

<details>
<summary>How a camera event reaches a caregiver</summary>

1. **Read the movement.** YOLO estimates body pose from camera frames. A GRU classifier looks at the sequence for signs of a fall. ONNX inference targets the Orange Pi.
2. **Queue the event.** FastAPI and Laravel services use Redis to process events. The prototype can queue events while offline.
3. **Notify the caregiver.** The prototype includes FCM, LINE and Telegram alert integrations. Caregivers can review the event in the Flutter app.

The screenshot documents the prototype interface. Independent results for offline recovery, deduplication and production reliability are unverified.

</details>

### KuConfer · IWEAYR-20

**Conference website · 19–22 January 2027**

I built API integrations and health checks, configured backend services, and documented the staging setup for the team.

<p>
  <a href="https://iweayr.sci.src.ku.ac.th/"><img src="./assets/buttons/conference.png" width="207" height="44" alt="IWEAYR-20 · Visit site"></a>
</p>

### Matchanu

**First place · KU Innovation Contest, November 2026**

<img src="./assets/matchanu-field.webp" width="1100" alt="Matchanu Raspberry Pi water-quality prototype photographed during the team’s presentation" loading="lazy">

Our team built Matchanu to measure dissolved oxygen, pH, temperature and turbidity in fish ponds. I worked on the infrastructure for the Raspberry Pi prototype. We won the undergraduate Science and Technology category.

<p>
  <a href="https://ratthaphon0.github.io/#matchanu"><img src="./assets/buttons/matchanu.png" width="201" height="44" alt="Matchanu · Explore"></a>
  <a href="https://sci.src.ku.ac.th/?p=17314"><img src="./assets/buttons/matchanu-award.png" width="247" height="44" alt="Matchanu · Award report"></a>
</p>

### SmartSign

**National finalist · Startup Thailand League 2026**

<img src="./assets/smartsign-finalist.webp" width="1100" alt="The SmartSign team at Startup Thailand League 2026" loading="lazy">

Our team built an AI sign language interpreter that turns text or speech into signing by a 3D avatar, and signing back into text or speech. I worked on the avatar’s motion sequences, adapted animations to its skeleton, and added checks for frozen playback.

<p>
  <a href="https://sci.src.ku.ac.th/?p=16675"><img src="./assets/buttons/smartsign.png" width="202" height="44" alt="SmartSign · Finalist"></a>
</p>

### Duriya

**Thai music practice with feedback on notes and rhythm**

<img src="./assets/duriya-practice.webp" width="1100" alt="Duriya Thai music practice prototype with its original pitch artwork" loading="lazy">

I helped build a Flutter prototype for Thai music students. It sends recorded WAV audio to a FastAPI backend for analysis, so teachers can review the experimental feedback alongside the practice session.

<p>
  <a href="https://ratthaphon0.github.io/#duriya"><img src="./assets/buttons/duriya.png" width="174" height="44" alt="Duriya · Explore"></a>
</p>

## Browse the code

### Smart Canteen

A seat-occupancy detection prototype with a React dashboard, FastAPI backend and YOLOv8 detector.

<p>
  <a href="https://github.com/ratthaphon0/SmartCanteen-proj"><img src="./assets/buttons/smart-canteen.png" width="230" height="44" alt="Smart Canteen · Source"></a>
</p>

### Thai Tourism Dashboard

An interactive view of hotel occupancy across Thailand’s 77 provinces from 2019 to 2023.

<p>
  <a href="https://thai-tourism-dashboard.vercel.app/"><img src="./assets/buttons/tourism-demo.png" width="196" height="44" alt="Tourism · Live demo"></a>
  <a href="https://github.com/ratthaphon0/thai-tourism-dashboard"><img src="./assets/buttons/tourism-source.png" width="178" height="44" alt="Tourism · Source"></a>
</p>

### AsixfShop

A PHP and MySQL storefront with a cart, checkout and product management.

<p>
  <a href="https://github.com/ratthaphon0/shopping-website"><img src="./assets/buttons/shop.png" width="193" height="44" alt="AsixfShop · Source"></a>
</p>

### Portfolio site

Source for the site and project write-ups.

<p>
  <a href="https://github.com/ratthaphon0/ratthaphon0.github.io"><img src="./assets/buttons/portfolio-source.png" width="192" height="44" alt="Portfolio · Source"></a>
</p>

## Tools I use

### Backend & data

**APIs & services** · `Python` `FastAPI` `PHP` `Laravel`<br>
**Databases & queues** · `SQL` `PostgreSQL` `MySQL` `SQL Server` `Redis`

### Mobile & web

**Mobile apps & alerts** · `Dart` `Flutter` `Firebase Cloud Messaging`<br>
**Web interfaces** · `TypeScript` `React` `Next.js` `Tailwind CSS`

### Computer vision & edge

**Detection & inference** · `YOLO` `OpenCV` `ONNX`<br>
**Edge hardware** · `Raspberry Pi` `Orange Pi`

### Development & delivery

**Environments** · `Docker` `Linux`<br>
**Version control** · `Git` `GitLab`

## GitHub activity

<p>
  <a href="https://github.com/ratthaphon0?tab=overview&amp;from=2026-01-01&amp;to=2026-11-26"><img src="./assets/buttons/contributions.png" width="186" height="44" alt="GitHub · Calendar for January–November 2026"></a>
</p>

<details>
<summary>Contribution and repository snapshot · 26 November 2026</summary>

<img src="./assets/contributions.svg" width="380" alt="120 contributions from January through 26 November 2026. Monthly counts: Jan 0, Feb 46, Mar 20, Apr 12, May 0, Jun 2, Jul 7, Aug 3, Sep 28, Oct 0, Nov 2."> <img src="./assets/repositories.svg" width="380" alt="14 public non-fork repositories by primary language. Python 6, JavaScript 2, unclassified 2, PHP 1, Shell 1, HTML 1, TypeScript 1.">

</details>
