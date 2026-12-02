<p><picture><img src="./assets/profile-cover.webp" width="1320" alt="Ratthaphon Khan — Backend, Flutter &amp; Applied AI"></picture></p>

<p>
  <picture>
    <source media="(prefers-reduced-motion: reduce)" srcset="./assets/sensors-to-apps-static.png">
    <img src="./assets/sensors-to-apps.svg" width="420" alt="From imagination">
  </picture>
</p>

**I train computer vision models and build backend APIs.** Caregivers can review fall alerts in the Flutter app I built for AFD-Care. I also worked on registration payments for IWEAYR-20, an international conference.

I study Digital Science and Technology at Kasetsart University, Sriracha Campus (**3.90/4.00**). I’m seeking a Backend / Software Engineering Co-op.

<p>
  <a href="https://ratthaphon0.github.io/"><img src="./assets/buttons/portfolio.png" width="121" height="28" alt="Portfolio"></a>
  <a href="https://www.linkedin.com/in/ratthaphon-khan-176577371/"><img src="./assets/buttons/linkedin.png" width="111" height="28" alt="LinkedIn"></a>
  <a href="https://github.com/ratthaphon0?tab=repositories"><img src="./assets/buttons/public-repositories.png" width="96" height="28" alt="GitHub repositories"></a>
</p>

<p>
  <picture>
    <source media="(max-width: 600px)" srcset="./assets/dividers/section-mobile.png">
    <img src="./assets/dividers/section.png" width="100%" height="18" alt="">
  </picture>
</p>

### Selected work

#### AFD-Care

**Fall detection and caregiver alerts**

<img src="./assets/afd-system.webp" width="1100" alt="AFD-Care dashboard showing cameras and fall alerts">

I connected the event-processing services and built the fall detection pipeline and Flutter app for this team prototype. A caregiver can open an alert, check the camera and look back at earlier events.

<p>
  <a href="https://ratthaphon0.github.io/#afd-care"><img src="./assets/buttons/afd-case-study.png" width="198" height="28" alt="AFD-Care case study"></a>
</p>

<details>
<summary>How a camera event reaches a caregiver</summary>

1. **Read the movement.** YOLO estimates body pose from camera frames. A GRU classifier looks at the sequence for signs of a fall. ONNX inference targets the Orange Pi.
2. **Queue the event.** FastAPI and Laravel services use Redis to process events. The prototype can queue events while offline.
3. **Notify the caregiver.** The prototype includes FCM, LINE and Telegram alert integrations. Caregivers can review the event in the Flutter app.

The screenshot documents the prototype interface. Independent results for offline recovery, deduplication and production reliability are unverified.

</details>

<p>
  <picture>
    <source media="(max-width: 600px)" srcset="./assets/dividers/project-mobile.png">
    <img src="./assets/dividers/project.png" width="100%" height="22" alt="">
  </picture>
</p>

#### KuConfer · IWEAYR-20

**Conference website · 19–22 January 2027**

<p>
  <picture>
    <img src="./assets/kuconfer-iweayr-cover.webp" width="1100" alt="KuConfer project cover with a screenshot of the official IWEAYR-20 conference website" loading="lazy">
  </picture>
</p>

I worked on the **payment flow** and **backend APIs**, and optimized **frontend performance**. I also added health checks, configured backend services, and documented the staging setup for the team.

<p>
  <a href="https://iweayr.sci.src.ku.ac.th/"><img src="./assets/buttons/conference.png" width="167" height="28" alt="Conference site for IWEAYR-20"></a>
</p>

<p>
  <picture>
    <source media="(max-width: 600px)" srcset="./assets/dividers/project-mobile.png">
    <img src="./assets/dividers/project.png" width="100%" height="22" alt="">
  </picture>
</p>

#### Matchanu

**First place · KU Innovation Contest, November 2026**

<img src="./assets/matchanu-field.webp" width="1100" alt="Matchanu Raspberry Pi water-quality prototype photographed during the team’s presentation" loading="lazy">

Our team built Matchanu to measure dissolved oxygen, pH, temperature and turbidity in fish ponds. I worked on the infrastructure for the Raspberry Pi prototype. We won the undergraduate Science and Technology category.

<p>
  <a href="https://ratthaphon0.github.io/#matchanu"><img src="./assets/buttons/matchanu.png" width="118" height="28" alt="Matchanu project"></a>
  <a href="https://sci.src.ku.ac.th/?p=17314"><img src="./assets/buttons/matchanu-award.png" width="150" height="28" alt="Award report for Matchanu"></a>
</p>

<p>
  <picture>
    <source media="(max-width: 600px)" srcset="./assets/dividers/project-mobile.png">
    <img src="./assets/dividers/project.png" width="100%" height="22" alt="">
  </picture>
</p>

#### SmartSign

**National finalist · Startup Thailand League 2026**

<img src="./assets/smartsign-finalist.webp" width="1100" alt="The SmartSign team at Startup Thailand League 2026" loading="lazy">

Our team built an AI sign language interpreter that turns text or speech into signing by a 3D avatar, and signing back into text or speech. I worked on the avatar’s motion sequences, adapted animations to its skeleton, and added checks for frozen playback.

<p>
  <a href="https://sci.src.ku.ac.th/?p=16675"><img src="./assets/buttons/smartsign.png" width="165" height="28" alt="Finalist report for SmartSign"></a>
</p>

<p>
  <picture>
    <source media="(max-width: 600px)" srcset="./assets/dividers/project-mobile.png">
    <img src="./assets/dividers/project.png" width="100%" height="22" alt="">
  </picture>
</p>

#### Duriya

**Thai music practice with feedback on notes and rhythm**

<img src="./assets/duriya-practice.webp" width="1100" alt="Duriya Thai music practice prototype with its original pitch artwork" loading="lazy">

I helped build a Flutter prototype for Thai music students. It sends recorded WAV audio to a FastAPI backend for analysis, so teachers can review the experimental feedback alongside the practice session.

<p>
  <a href="https://ratthaphon0.github.io/#duriya"><img src="./assets/buttons/duriya.png" width="96" height="28" alt="Duriya project"></a>
</p>

<p>
  <picture>
    <source media="(max-width: 600px)" srcset="./assets/dividers/section-mobile.png">
    <img src="./assets/dividers/section.png" width="100%" height="18" alt="">
  </picture>
</p>

### Browse the code

#### Smart Canteen

A seat-occupancy detection prototype with a React dashboard, FastAPI backend and YOLOv8 detector.

<p>
  <a href="https://github.com/ratthaphon0/SmartCanteen-proj"><img src="./assets/buttons/smart-canteen.png" width="97" height="28" alt="Source for Smart Canteen"></a>
</p>

<p><picture><img src="./assets/dividers/entry.png" width="218" height="8" alt=""></picture></p>

#### Thai Tourism Dashboard

An interactive view of hotel occupancy across Thailand’s 77 provinces from 2019 to 2023.

<p>
  <a href="https://thai-tourism-dashboard.vercel.app/"><img src="./assets/buttons/tourism-demo.png" width="118" height="28" alt="Live demo for Thai Tourism Dashboard"></a>
  <a href="https://github.com/ratthaphon0/thai-tourism-dashboard"><img src="./assets/buttons/tourism-source.png" width="97" height="28" alt="Source for Thai Tourism Dashboard"></a>
</p>

<p><picture><img src="./assets/dividers/entry.png" width="218" height="8" alt=""></picture></p>

#### AsixfShop

A PHP and MySQL storefront with a cart, checkout and product management.

<p>
  <a href="https://github.com/ratthaphon0/shopping-website"><img src="./assets/buttons/shop.png" width="97" height="28" alt="Source for AsixfShop"></a>
</p>

<p><picture><img src="./assets/dividers/entry.png" width="218" height="8" alt=""></picture></p>

#### Portfolio site

Source for the site and project write-ups.

<p>
  <a href="https://github.com/ratthaphon0/ratthaphon0.github.io"><img src="./assets/buttons/portfolio-source.png" width="133" height="28" alt="Site source for the portfolio"></a>
</p>

<p>
  <picture>
    <source media="(max-width: 600px)" srcset="./assets/dividers/section-mobile.png">
    <img src="./assets/dividers/section.png" width="100%" height="18" alt="">
  </picture>
</p>

### Tools I use

<!-- Tool artwork from Devicon and theSVG. SQL and Orange Pi use database and board symbols. -->

<p>
  <strong>Backend &amp; data</strong><br>
  <img src="./assets/tool-python.svg" width="36" height="36" loading="lazy" alt="Python" title="Python">
  <img src="./assets/tool-fastapi.svg" width="36" height="36" loading="lazy" alt="FastAPI" title="FastAPI">
  <img src="./assets/tool-php.svg" width="36" height="36" loading="lazy" alt="PHP" title="PHP">
  <img src="./assets/tool-laravel.svg" width="36" height="36" loading="lazy" alt="Laravel" title="Laravel">
  <img src="./assets/tool-sql.svg" width="36" height="36" loading="lazy" alt="SQL" title="SQL">
  <img src="./assets/tool-postgresql.svg" width="36" height="36" loading="lazy" alt="PostgreSQL" title="PostgreSQL">
  <img src="./assets/tool-mysql.svg" width="36" height="36" loading="lazy" alt="MySQL" title="MySQL">
  <img src="./assets/tool-sqlserver.svg" width="36" height="36" loading="lazy" alt="SQL Server" title="SQL Server">
  <img src="./assets/tool-redis.svg" width="36" height="36" loading="lazy" alt="Redis" title="Redis">
</p>

<p>
  <strong>Mobile &amp; web</strong><br>
  <img src="./assets/tool-dart.svg" width="36" height="36" loading="lazy" alt="Dart" title="Dart">
  <img src="./assets/tool-flutter.svg" width="36" height="36" loading="lazy" alt="Flutter" title="Flutter">
  <img src="./assets/tool-typescript.svg" width="36" height="36" loading="lazy" alt="TypeScript" title="TypeScript">
  <img src="./assets/tool-react.svg" width="36" height="36" loading="lazy" alt="React" title="React">
  <img src="./assets/tool-nextjs.svg" width="36" height="36" loading="lazy" alt="Next.js" title="Next.js">
  <img src="./assets/tool-tailwindcss.svg" width="36" height="36" loading="lazy" alt="Tailwind CSS" title="Tailwind CSS">
  <img src="./assets/tool-firebase.svg" width="36" height="36" loading="lazy" alt="Firebase Cloud Messaging" title="Firebase Cloud Messaging">
</p>

<p>
  <strong>Computer vision &amp; edge</strong><br>
  <img src="./assets/tool-yolo.svg" width="36" height="36" loading="lazy" alt="YOLO" title="YOLO">
  <img src="./assets/tool-opencv.svg" width="36" height="36" loading="lazy" alt="OpenCV" title="OpenCV">
  <img src="./assets/tool-onnx.svg" width="36" height="36" loading="lazy" alt="ONNX" title="ONNX">
  <img src="./assets/tool-raspberrypi.svg" width="36" height="36" loading="lazy" alt="Raspberry Pi" title="Raspberry Pi">
  <img src="./assets/tool-orangepi.svg" width="36" height="36" loading="lazy" alt="Orange Pi" title="Orange Pi">
</p>

<p>
  <strong>Development &amp; delivery</strong><br>
  <img src="./assets/tool-docker.svg" width="36" height="36" loading="lazy" alt="Docker" title="Docker">
  <img src="./assets/tool-linux.svg" width="36" height="36" loading="lazy" alt="Linux" title="Linux">
  <img src="./assets/tool-git.svg" width="36" height="36" loading="lazy" alt="Git" title="Git">
  <img src="./assets/tool-gitlab.svg" width="36" height="36" loading="lazy" alt="GitLab" title="GitLab">
</p>

<p>
  <picture>
    <source media="(max-width: 600px)" srcset="./assets/dividers/section-mobile.png">
    <img src="./assets/dividers/section.png" width="100%" height="18" alt="">
  </picture>
</p>

### GitHub activity

<p>
  <a href="https://github.com/ratthaphon0?tab=overview&amp;from=2026-01-01&amp;to=2026-11-26"><img src="./assets/buttons/contributions.png" width="224" height="28" alt="Contribution calendar for January–November 2026"></a>
</p>

<details>
<summary>Contribution and repository snapshot · 26 November 2026</summary>

<img src="./assets/contributions.svg" width="380" alt="120 contributions from January through 26 November 2026. Monthly counts: Jan 0, Feb 46, Mar 20, Apr 12, May 0, Jun 2, Jul 7, Aug 3, Sep 28, Oct 0, Nov 2."> <img src="./assets/repositories.svg" width="380" alt="14 public non-fork repositories by primary language. Python 6, JavaScript 2, unclassified 2, PHP 1, Shell 1, HTML 1, TypeScript 1.">

</details>
