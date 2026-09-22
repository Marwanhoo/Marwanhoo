<h1 align="center">Muhammad Anwar Marwan</h1>

<p align="center">
  <b>Senior Mobile Software Engineer</b> | Flutter • Android • iOS 👨‍💻
</p>

<p align="center">
  <b>I take businesses from the ground and paper to digital products people use every day.</b>
</p>

<p align="center">
  Production mobile apps for companies in Egypt 🇪🇬, Saudi Arabia 🇸🇦 and Kuwait 🇰🇼, owned end to end: requirements, architecture, build, store release and what comes after launch. AI-powered features in production, and an AI-native workflow that ships faster.
</p>

<p align="center">
  <a href="https://linkedin.com/in/marwanhoo"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>&nbsp;
  <a href="https://wa.me/+201090039341"><img src="https://img.shields.io/badge/WhatsApp-25D366?style=for-the-badge&logo=whatsapp&logoColor=white" alt="WhatsApp"/></a>&nbsp;
  <a href="mailto:Muh.Marwanhoo@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/></a>
  <!-- CV button returns here once the new ATS-friendly CV is ready:
  <a href="CV_LINK"><img src="https://img.shields.io/badge/Download_CV-0EA5E9?style=for-the-badge&logoColor=white" alt="Download CV"/></a>
  -->
</p>

<p align="center">
  <sub>Available for freelance and contract projects &nbsp;·&nbsp; Cairo, Egypt &nbsp;·&nbsp; Remote-friendly</sub><br/>
  <sub><a href="https://marwanhoo.bio.link/">All links</a> &nbsp;·&nbsp; <a href="https://twitter.com/devmarwan">X</a> &nbsp;·&nbsp; <a href="https://fb.com/marwanhoo">Facebook</a></sub>
</p>

<br/>

<div align="center">

| 10+ | 3 | 8+ | 3 |
|:---:|:---:|:---:|:---:|
| apps shipped | markets &nbsp;🇪🇬 🇸🇦 🇰🇼 | industries | app stores |

</div>

<br/>

## How I create value

<table>
  <tr>
    <td width="64" align="center" valign="middle"><h3>🏗️</h3></td>
    <td valign="middle"><b>From the ground and paper to digital.</b> Lawyers, real estate offices, contractors, retailers: I turn how a business already works into an app its customers use, from requirements and flows to launch.</td>
  </tr>
  <tr>
    <td width="64" align="center" valign="middle"><h3>🧭</h3></td>
    <td valign="middle"><b>End-to-end ownership.</b> On several products I ran the whole life cycle: requirements, UI/UX coordination, architecture, development, QA, store release, monitoring and iteration.</td>
  </tr>
  <tr>
    <td width="64" align="center" valign="middle"><h3>🤖</h3></td>
    <td valign="middle"><b>AI-native engineering.</b> I ship AI features to production, such as virtual try-on and smart matching, and I build with an AI-native workflow, using Claude and modern tooling daily, to move from idea to store faster.</td>
  </tr>
</table>

<br/>

## Projects

<sub>Ordered from the largest impact down. Download figures are approximate combined iOS + Android totals from store consoles and analytics.</sub>

<br/>

<!-- ═══════════════ 01 · LocallyEG ═══════════════ -->
<table>
  <tr>
    <td width="110" align="center" valign="top">
      <a href="https://apps.apple.com/us/app/locallyeg/id6743131334"><img src="https://is1-ssl.mzstatic.com/image/thumb/PurpleSource221/v4/19/40/57/194057e1-1175-afce-a318-e48c0684dddf/Placeholder.mill/512x512bb-75.webp" width="80" height="80" alt="LocallyEG app icon" /></a>
    </td>
    <td valign="top">
      <h3>LocallyEG</h3>
      <img src="https://img.shields.io/badge/E--commerce_%C2%B7_Fashion-374151?style=flat-square" alt="E-commerce · Fashion" />
      <img src="https://img.shields.io/badge/Egypt_%C2%B7_GCC-374151?style=flat-square" alt="Egypt · GCC" />
      <br /><br />
      <sub><b>Mobile Lead</b> &nbsp;·&nbsp; Teleoceans</sub><br />
      <sub><b>50K+ downloads</b> &nbsp;·&nbsp; iOS + Android</sub>
      <p>Locally is Egypt's first boutique for local fashion brands: the latest pieces from more than 100 Egyptian designers, sold through the app, the website and six physical stores, with prices in each shopper's own currency across Egypt and all six GCC countries.</p>
      <p>I took over a codebase that did not reflect how the business actually ran: disconnected flows, poor performance and an unstable experience. Working from the real operation, from the stores to the back office, I reworked every flow around the business, restructured the app into a clean Flutter architecture and delivered the features that now define the product. The rebuilt app has since passed 50K downloads across iOS and Android.</p>
      <p><b>Owned the entire mobile side end to end:</b> technical handover, re-architecture, feature roadmap, UI reviews with the designer, backend requirements, store releases, production monitoring and the internal release tooling.</p>
      <details>
        <summary><b>Engineering details</b></summary>
        <br />
        <b>Scope</b><br />
        <sub>Handover of a live legacy app → performance and code audit → feature-first rebuild in Flutter with Clean Architecture layers → feature delivery → store releases → production monitoring</sub>
        <br /><br />
        <b>What I built</b>
        <ul>
          <li><b>AI "Try Before You Buy":</b> a virtual fitting room. The shopper picks a photo from the camera or gallery, the AI renders the product on them, and the results are saved to their profile.</li>
          <li><b>Shoppable Reels:</b> a vertical video feed streamed through Cloudflare Stream, autoplaying as it comes into view, with the featured products pinned for one-tap purchase.</li>
          <li><b>Seven markets, one app:</b> Egypt plus all six GCC countries. Country and currency are detected automatically, can be switched by the shopper, and travel with every request so prices and shipping rates are always right.</li>
          <li><b>Payments:</b> Paymob hosted checkout plus cash on delivery, with the success, pending and failure flows handled in-app.</li>
          <li><b>Live order tracking:</b> Packing → Picked → In transit → Delivered, with refund and cancellation states, synced with the operations dashboard.</li>
          <li><b>Controlled releases:</b> soft and forced update flows per platform, driven by version flags managed from <a href="https://locallyeg.web.app/">Locally Dashboard</a>, a Flutter Web tool I built on Firebase Hosting.</li>
          <li><b>Re-architecture:</b> feature-first structure with Clean Architecture layers, Cubit state management, dependency injection and typed error handling, replacing the tangled legacy code.</li>
          <li><b>Production health:</b> Sentry crash and ANR reporting in release builds, Firebase Analytics screen tracking, Firebase App Distribution for test builds.</li>
          <li><b>Also shipped:</b> loyalty points and rewards, promo codes, wishlist, refunds, in-app support chat and issue reporting, store locator with map, size guides, guest browsing, English and Arabic with in-app switching.</li>
        </ul>
        <b>Footprint</b><br />
        <sub>45 feature modules &nbsp;·&nbsp; about 42,000 lines of Dart &nbsp;·&nbsp; live at v3.8 on both stores</sub>
        <br /><br />
        <b>System context</b><br />
        <sub>The app talks to a Laravel API layer on top of Odoo, which runs all six stores and the back office, so stock, orders and pricing live in one system.</sub>
        <br /><br />
        <b>Stack</b><br />
        <img src="https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white" alt="Flutter" />
        <img src="https://img.shields.io/badge/Dart-0175C2?style=flat-square&logo=dart&logoColor=white" alt="Dart" />
        <img src="https://img.shields.io/badge/Clean_Architecture-374151?style=flat-square" alt="Clean Architecture" />
        <img src="https://img.shields.io/badge/Cubit-374151?style=flat-square" alt="Cubit" />
        <img src="https://img.shields.io/badge/get__it-374151?style=flat-square" alt="get_it" />
        <img src="https://img.shields.io/badge/Dio-374151?style=flat-square" alt="Dio" />
        <img src="https://img.shields.io/badge/go__router-374151?style=flat-square" alt="go_router" />
        <img src="https://img.shields.io/badge/Firebase-FFCA28?style=flat-square&logo=firebase&logoColor=black" alt="Firebase" />
        <img src="https://img.shields.io/badge/Sentry-362D59?style=flat-square&logo=sentry&logoColor=white" alt="Sentry" />
        <img src="https://img.shields.io/badge/Cloudflare_Stream-F38020?style=flat-square&logo=cloudflare&logoColor=white" alt="Cloudflare Stream" />
        <img src="https://img.shields.io/badge/Paymob-374151?style=flat-square" alt="Paymob" />
        <img src="https://img.shields.io/badge/Laravel_API-FF2D20?style=flat-square&logo=laravel&logoColor=white" alt="Laravel API" />
        <img src="https://img.shields.io/badge/Odoo-714B67?style=flat-square&logo=odoo&logoColor=white" alt="Odoo" />
        <img src="https://img.shields.io/badge/Flutter_Web_%C2%B7_Firebase_Hosting-374151?style=flat-square" alt="Flutter Web on Firebase Hosting" />
        <br /><br />
      </details>
      <br />
      <a href="https://apps.apple.com/us/app/locallyeg/id6743131334"><img src="https://img.shields.io/badge/App_Store-000000?style=for-the-badge&logo=apple&logoColor=white" alt="App Store" /></a>&nbsp;
      <a href="https://play.google.com/store/apps/details?id=com.locallyeg"><img src="https://img.shields.io/badge/Google_Play-34A853?style=for-the-badge&logo=googleplay&logoColor=white" alt="Google Play" /></a>&nbsp;
      <a href="https://locallyeg.com/"><img src="https://img.shields.io/badge/Website-4285F4?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Website" /></a>
      <br /><br />
      <sub><a href="https://locallyeg.com/our-stores">Stores in Egypt</a> &nbsp;·&nbsp; <a href="https://www.instagram.com/locally__eg">Instagram</a> &nbsp;·&nbsp; <a href="https://www.facebook.com/locallyeg">Facebook</a> &nbsp;·&nbsp; <a href="https://www.linkedin.com/company/the-locally-experience/">LinkedIn</a></sub>
    </td>
  </tr>
</table>

<br/>

<!-- ═══════════════════════════════════════════════════════════════════════
     LEGACY CARDS BELOW: kept from the previous README so nothing is lost.
     Each one will be rebuilt in the new card format, project by project,
     in this order: Mohameek → Namaa → Kuwait Real Estate → Asahl Tasira →
     Savior → Gymmawy / VIT → Trato → Maqadhina → Matlobak → Hasry.
     Aqarwy (new) will be added when we reach it.
     ═══════════════════════════════════════════════════════════════════════ -->

<!-- ──────────────── Mohameek ──────────────── -->

<details open>
<summary><h3><img src="https://is1-ssl.mzstatic.com/image/thumb/PurpleSource211/v4/4b/33/19/4b331906-5194-8361-1e7e-b1ba8bb366fd/Placeholder.mill/400x400bb-75.webp" width="28" style="border-radius: 6px;" /> Mohameek</h3></summary>

> ⚖️ Legal help in Egypt, right in your pocket.  
> Mohameek connects you with verified Egyptian lawyers for fast, reliable legal consultations — whether you need quick advice or ongoing support. Built for Egypt, in Arabic, and designed to make legal help simple for everyone 🇪🇬
>
> **My Role & Cross-Functional Leadership:**  
> Acting as the Technical Lead & End-to-End Owner, I took full responsibility for turning the project's vision into a market-ready reality. I went beyond coding by deeply involving myself in the core business logic, collaborating directly with the UI/UX design team, and coordinating seamlessly with both the Backend and Web (Frontend) teams. My primary goal was to bridge the gap between complex business requirements and technical execution, ensuring a cohesive and flawless product delivery.
>
> The core challenge was to build a highly secure, stable, and real-time communication platform that completely digitalizes the traditional lawyer-client meeting. I focused heavily on system stability, ensuring edge cases like network disconnections, app versioning, and system maintenance were handled gracefully — all while being perfectly synced with a massive backend infrastructure.
>
> **Key Features & Technical Highlights:**
> - 🎯 **End-to-End Product Delivery** — Steered the product lifecycle from initial business analysis and design architecture to cross-team coordination (Backend/Web) and final deployment.
> - 🤖 **AI-Powered Legal Matching** — Developed a smart routing feature where users describe their legal issues, and the system intelligently matches them with the appropriate legal expert based on specialty and degree.
> - 🎥 **Virtual Consultations** — Integrated the Vconnct SDK to enable high-quality video, audio, and text chat consultations directly within the app, complete with secure document sharing.
> - 📅 **Advanced Scheduling & Payments** — Created a comprehensive consultation booking system (15 to 60 minutes), fully integrated with the Fawry payment gateway.
> - 📊 **Full Dashboard Synchronization** — Linked the app seamlessly with a centralized management dashboard handling a dynamic Fee Engine, custom CMS, and real-time monitoring of revenues, refunds, verifications, and app configurations.
> - 🛡️ **Authentication & User Management** — Implemented seamless social logins (Apple & Google), role-based access, and complete account management including secure account deletion.
> - ⚙️ **Clean Architecture & Robustness** — Architected the entire codebase using Clean Architecture and Bloc for highly scalable state management. Built with Dark Mode, Multi-language support (Arabic, English, French), Offline-first UI, Maintenance Mode, and Force Update triggers.

<p>
  <a href="https://apps.apple.com/us/app/mohameek/id6757976609" target="_blank"><img src="https://img.shields.io/badge/Apple_App_Store-000000?style=for-the-badge&logo=apple&logoColor=white" alt="Apple App Store"/></a>&nbsp;
  <a href="https://play.google.com/store/apps/details?id=com.teleoceans.mohameek" target="_blank"><img src="https://img.shields.io/badge/Google_Play_Store-34A853?style=for-the-badge&logo=android&logoColor=white" alt="Google Play Store"/></a>&nbsp;
  <a href="https://www.mohameek.com/" target="_blank"><img src="https://img.shields.io/badge/Website-4285F4?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Website"/></a>&nbsp;
  <a href="https://geleh-eg.com/about-ar.html" target="_blank"><img src="https://img.shields.io/badge/Web_(Geleh)-0EA5E9?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Geleh Website"/></a>&nbsp;
  <a href="https://mohameek-dashboard.teleoceans-hostings.cloud/" target="_blank"><img src="https://img.shields.io/badge/Dashboard-FF6D00?style=for-the-badge&logo=vercel&logoColor=white" alt="Dashboard"/></a>&nbsp;
 <!-- <a href="https://mohameek-stage.teleoceans-hostings.cloud/docs#/" target="_blank"><img src="https://img.shields.io/badge/Swagger_API-85EA2D?style=for-the-badge&logo=swagger&logoColor=black" alt="Swagger API"/></a> -->
</p>

</details>

---
<!-- ──────────────── Namaa ──────────────── -->

<details open>
<summary><h3><img src="https://is1-ssl.mzstatic.com/image/thumb/PurpleSource211/v4/78/cc/ab/78ccab89-2694-bc64-3aa7-cc4c6ad6cb49/Placeholder.mill/400x400bb-75.webp" width="28" style="border-radius: 6px;" /> Namaa &nbsp;<img src="https://img.shields.io/badge/🔥_+1M_Downloads-10B981?style=flat-square&logoColor=white" alt="+1M Downloads" /></h3></summary>

> 🏛️ The official application for the Saudi Ministry of Environment, Water and Agriculture 🇸🇦  
> Includes services such as organic products and inputs, events, agricultural products, water, agriculture, and livestock reports, scheduling appointments to visit the ministry headquarters and its branches, and much more. It also provides a service directory for seven sectors: water, agriculture, livestock, environment, fisheries, land and surveying, and general services for individuals, businesses, government agencies, visitors to the Kingdom, and volunteer organizations.
>
> **My Role & Engineering Approach:**  
> Working on "Naama," the official application for the Saudi Ministry of Environment, Water and Agriculture, was a significant milestone that required strictly adhering to government-level security, performance, and scalability standards. With over 1 million active downloads, my role as a Senior Flutter Developer involved writing highly optimized, bug-free code that could handle massive daily traffic and complex data rendering without compromising the user experience.
>
> **Key Features & Technical Highlights:**
> - 🏛️ **Clean Architecture & Scalability** — Architected and maintained the application using Clean Architecture principles, ensuring a decoupled and testable codebase. Utilized Bloc for predictable and highly efficient state management to handle complex data flows smoothly.
> - 📂 **Massive Service Directory** — Integrated and managed a complex, multi-layered service directory covering 7 critical national sectors: water, agriculture, livestock, environment, fisheries, land and surveying, and general services.
> - 👥 **Dynamic Multi-Role System** — Handled the business logic and UI adaptations required to serve diverse user categories, providing customized experiences for individuals, commercial entities, government agencies, and visitors.
> - 📅 **Advanced Booking & Reporting** — Developed robust features for scheduling official appointments at ministry branches and implemented interactive forms for submitting agricultural and livestock reports.
> - ⚡ **Performance Optimization** — Ensured the app remained highly responsive despite the enormous amount of data being fetched and rendered from the ministry's backend, maintaining smooth scrolling and quick transitions.

<p>
  <a href="https://apps.apple.com/sa/app/%D9%86%D9%85%D8%A7/id1403130251" target="_blank"><img src="https://img.shields.io/badge/Apple_App_Store-000000?style=for-the-badge&logo=apple&logoColor=white" alt="Apple App Store"/></a>&nbsp;
  <a href="https://play.google.com/store/apps/details?id=com.mewa.mowecitizens" target="_blank"><img src="https://img.shields.io/badge/Google_Play_Store-34A853?style=for-the-badge&logo=android&logoColor=white" alt="Google Play Store"/></a>&nbsp;
  <a href="https://naama.sa/" target="_blank"><img src="https://img.shields.io/badge/Website-4285F4?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Website"/></a>
</p>

</details>

---

<!-- ──────────────── Kuwait Real Estate ──────────────── -->

<details open>
<summary><h3><img src="https://is1-ssl.mzstatic.com/image/thumb/PurpleSource221/v4/30/5a/10/305a103b-2b6a-b713-a9a7-11274c9c7853/Placeholder.mill/400x400bb-75.webp" width="28" style="border-radius: 6px;" /> Kuwait Real Estate &nbsp;<img src="https://img.shields.io/badge/🔥_+100K_Downloads-8B5CF6?style=flat-square&logoColor=white" alt="+100K Downloads" /></h3></summary>

> 🏠 The only specialized real estate guide in Kuwait — **Q8AQAR.COM** 🇰🇼  
> Hundreds of real estate ads added daily (sale, rent or exchange) by licensed offices and companies.
>
> **The Business Context: Kuwait's Fast-Paced Real Estate Market**  
> The Kuwaiti real estate market is highly dynamic and deeply interconnected with rapid daily transactions. Unlike typical real estate platforms, "q8aqar" caters to a unique market where concepts like government housing "Exchange" (البدل), private residential sales, and investment rentals move at lightning speed. With hundreds of official real estate offices adding over 750 new listings daily, the platform serves as the premier, real-time pulse of Kuwait's property market.
>
> **The Challenge & My Role:**  
> Despite the platform's massive popularity (+100K downloads), the legacy application struggled to keep up with the sheer volume of daily data (high-res images, real-time listings) and modern UI standards. My primary objective as a Senior Flutter Developer was to completely rebuild the application from the ground up. The goal was to transform it into a highly stable, blazingly fast, and visually modern platform capable of handling intense daily traffic and massive media rendering without compromising performance.
>
> **Technical Architecture & Key Achievements:**
> - 🚀 **App Re-Architecture & Complete Rebuild** — Led the end-to-end refactoring and rebuild of the legacy codebase, implementing a scalable architecture to reduce technical debt, drastically minimize crash rates, and ensure long-term highest stability.
> - ⚡ **High-Performance Data Handling** — Optimized the app's performance to smoothly handle the influx of 750+ new daily listings. Implemented advanced list rendering, pagination, and caching strategies to ensure rapid loading and browsing speeds, entirely eliminating UI freezing.
> - 🖼️ **Advanced Media & Image Optimization** — Engineered a highly optimized image viewing system including efficient caching of high-resolution property images and seamless cross-platform sharing capabilities for brokers and buyers.
> - 📱 **Modern, Adaptive UI/UX** — Developed a completely new, responsive user interface designed specifically to support the latest device aspect ratios and high-refresh-rate screens across iOS, Android, and Huawei devices.
> - 🔔 **Real-Time Market Alerts** — Integrated robust push notification services (for new offers and "Badal" opportunities), ensuring investors and property seekers receive instantaneous updates in a highly competitive market.
> - 🌐 **Cross-Store Deployment** — Successfully managed the deployment pipelines and customized builds to meet the strict guidelines of the Apple App Store, Google Play, and Huawei App Gallery.

<p>
  <a href="https://apps.apple.com/us/app/%D8%B9%D9%82%D8%A7%D8%B1%D8%A7%D8%AA-%D8%A7%D9%84%D9%83%D9%88%D9%8A%D8%AA/id6450605820" target="_blank"><img src="https://img.shields.io/badge/Apple_App_Store-000000?style=for-the-badge&logo=apple&logoColor=white" alt="Apple App Store"/></a>&nbsp;
  <a href="https://play.google.com/store/apps/details?id=com.q8aqar.com" target="_blank"><img src="https://img.shields.io/badge/Google_Play_Store-34A853?style=for-the-badge&logo=android&logoColor=white" alt="Google Play Store"/></a>&nbsp;
  <a href="https://q8aqar.com/" target="_blank"><img src="https://img.shields.io/badge/Website-4285F4?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Website"/></a>
</p>

</details>

---

<!-- ──────────────── Asahl Tasira ──────────────── -->

<details open>
<summary><h3><img src="https://is1-ssl.mzstatic.com/image/thumb/PurpleSource211/v4/4d/3f/86/4d3f866f-a343-d14e-5ec8-d5be6a964bd8/Placeholder.mill/400x400bb-75.webp" width="28" style="border-radius: 6px;" /> Asahl Tasira — أسهل تسعيرة &nbsp;<img src="https://img.shields.io/badge/🔥_+50K_Downloads-8B5CF6?style=flat-square&logoColor=white" alt="+50K Downloads" /></h3></summary>

> 🏗️ A Saudi marketplace app that connects people and companies who need construction and home services with vetted, certified suppliers, contractors, and technicians who then submit competitive price quotes 🇸🇦  
> It connects individuals or companies seeking various services with certified suppliers capable of providing competitive quotes upon request. Think of it as a "reverse marketplace" or RFQ (request-for-quote) platform for the building and home-maintenance sector — instead of you calling around, the suppliers come to you with bids.
>
> **How it works:**  
> The core flow is: the user sends a request with the details of the service needed, receives several quotes from certified suppliers inside the app, reviews them and picks the most suitable in terms of price and quality, then pays electronically through the app's secure system while tracking the order and communicating with the supplier until the service is complete. Quotes typically arrive in under 5 minutes after the request is sent, and you compare on price, ratings, and execution time before choosing.
>
> **Services covered:**  
> The app aims to be an all-in-one hub. It covers construction and building, electrical work, plumbing, carpentry, glass and aluminum, kitchens and cabinets, and interior finishing, plus more specific categories like interlock/curbstones, ceramic and porcelain, ready-mix concrete, AC, cleaning, and painting.
>
> **Key Features:**
> - 🔍 **Vetted supplier network** — suppliers go through screening that includes verifying commercial registration, reviewing experience and past projects, checking ratings and reputation, and ongoing performance monitoring.
> - ⚡ **Multiple quotes fast** — with full pricing transparency (detailed quotes, no hidden fees).
> - 💳 **Flexible, secure payments** — electronic or cash payment, wallet payment with recharge, and installment options.
> - 📦 **Real-time order tracking** — in-app chat with suppliers, file/photo uploads, and a rating/review system after completion.
> - 📞 **Customer support** — via phone, WhatsApp, and in-app.
>
> **Business model:**  
> Registration and use are completely free for project owners — you only pay the supplier you choose after agreeing on a price. It's a two-sided marketplace: project owners on one side, suppliers/contractors/technicians on the other.


<p>
  <a href="https://apps.apple.com/us/app/%D8%A7%D8%B3%D9%87%D9%84-%D8%AA%D8%B3%D8%B9%D9%8A%D8%B1%D8%A9/id6748383709" target="_blank"><img src="https://img.shields.io/badge/Apple_App_Store-000000?style=for-the-badge&logo=apple&logoColor=white" alt="Apple App Store"/></a>&nbsp;
  <a href="https://play.google.com/store/apps/details?id=com.mhsneen.tasera" target="_blank"><img src="https://img.shields.io/badge/Google_Play_Store-34A853?style=for-the-badge&logo=android&logoColor=white" alt="Google Play Store"/></a>&nbsp;
  <a href="https://site.asahltasira.sa/" target="_blank"><img src="https://img.shields.io/badge/Website-4285F4?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Website"/></a>
</p>

</details>

---

<!-- ──────────────── Savior ──────────────── -->

<details open>
<summary><h3><img src="https://is1-ssl.mzstatic.com/image/thumb/PurpleSource221/v4/43/75/89/4375895e-2dc4-70ce-3640-fc7d5ca1d139/Placeholder.mill/400x400bb-75.webp" width="28" style="border-radius: 6px;" /> Savior — The Ultimate Rescuer</h3></summary>

> 💻 We are a software team who turned an idea into a real product in Riyadh, Saudi Arabia 🇸🇦  
> This project was a full freelance collaboration — we took it from scratch and delivered it end-to-end ✨
>
> Are you looking for an easy and fast way to find the best technicians for different maintenance services? 🔍  
> **Savior** connects you directly with top specialists in plumbing 🔧, electricity ⚡, carpentry 🪚, air conditioning ❄️ and more!
>
> The project is one application with two versions:
> - 👤 **Customer side** – submits a request and chooses service details
> - 🛠️ **Technician side** – receives requests and sends price offers

<p>
  <a href="https://apps.apple.com/us/app/%D8%A7%D9%84%D9%85%D9%86%D9%82%D8%B0-%D8%A7%D9%84%D8%B4%D8%A7%D9%85%D9%84/id6749821522" target="_blank"><img src="https://img.shields.io/badge/Apple_App_Store-000000?style=for-the-badge&logo=apple&logoColor=white" alt="Apple App Store"/></a>&nbsp;
  <a href="https://play.google.com/store/apps/details?id=com.art4muslim.savior" target="_blank"><img src="https://img.shields.io/badge/Google_Play_Store-34A853?style=for-the-badge&logo=android&logoColor=white" alt="Google Play Store"/></a>
</p>

</details>

---

<!-- ──────────────── VIT Club / Gymmawy ──────────────── -->

<details open>
<summary><h3><img src="https://is1-ssl.mzstatic.com/image/thumb/Purple126/v4/9c/85/2d/9c852d3c-61cf-00bc-c0c9-7fddeb969ace/AppIcon-0-0-1x_U007emarketing-0-0-0-10-0-0-sRGB-0-0-0-GLES2_U002c0-512MB-85-220-0-0.png/400x400ia-75.webp" width="28" style="border-radius: 6px;" /> VIT Club — GYMMAWY</h3></summary>

> A women's sports club meeting all your fitness needs under one roof — multiple devices, diverse classes, and an integrated staff of female trainers and administrators.

<p>
  <a href="https://apps.apple.com/sa/app/vit-fitness/id1645092433" target="_blank"><img src="https://img.shields.io/badge/Apple_App_Store-000000?style=for-the-badge&logo=apple&logoColor=white" alt="Apple App Store"/></a>&nbsp;
  <a href="https://play.google.com/store/apps/details?id=com.gymmawy.vit" target="_blank"><img src="https://img.shields.io/badge/Google_Play_Store-34A853?style=for-the-badge&logo=android&logoColor=white" alt="Google Play Store"/></a>
</p>

</details>

---

<!-- ──────────────── Trato ──────────────── -->

<details open>
<summary><h3><img src="https://is1-ssl.mzstatic.com/image/thumb/PurpleSource221/v4/d0/31/71/d03171e0-ef83-4f3e-1d71-c2a34bce8632/Placeholder.mill/400x400bb-75.webp" width="28" style="border-radius: 6px;" /> Trato</h3></summary>

> A smart and free guide to instant discounts ⚡  
> Trato provides amazing offers and instant discounts throughout the year, plus a free smart guide to get anywhere easily.
>
> - 🛍️ Discounts from the largest stores & brands in Egypt
> - 🎁 Exclusive offers & valuable gifts
> - 🗺️ Smart guide to shopping centers, schools, clubs & more
> - ⭐ **Trato Premium** for an enhanced experience

<p>
  <a href="https://apps.apple.com/eg/app/trato/id1457897864" target="_blank"><img src="https://img.shields.io/badge/Apple_App_Store-000000?style=for-the-badge&logo=apple&logoColor=white" alt="Apple App Store"/></a>&nbsp;
  <a href="https://play.google.com/store/apps/details?id=com.fusion.codin.trato" target="_blank"><img src="https://img.shields.io/badge/Google_Play_Store-34A853?style=for-the-badge&logo=android&logoColor=white" alt="Google Play Store"/></a>
</p>

</details>

---

<!-- ──────────────── Maqadhina ──────────────── -->

<details open>
<summary><h3><img src="https://is1-ssl.mzstatic.com/image/thumb/Purple211/v4/6a/21/09/6a210994-582f-0c34-0080-13d41a3b67a4/AppIcon-1x_U007emarketing-0-11-0-85-220-0.png/400x400ia-75.webp" width="28" style="border-radius: 6px;" /> Maqadhina</h3></summary>

> Your perfect destination for all daily needs — groceries, fresh foods, bakery items, organic products and more.
>
> - 🌍 Available in **4 languages**: Arabic 🇸🇦, English 🇬🇧, Urdu 🇵🇰 & Indonesian 🇮🇩
> - 💾 **Save baskets** — keep multiple baskets and return to them anytime
> - 📤 **Share baskets** — send your shopping list to someone else

<p>
  <a href="https://apps.apple.com/us/app/%D9%85%D9%82%D8%A7%D8%B6%D9%8A%D9%86%D8%A7/id6741382882" target="_blank"><img src="https://img.shields.io/badge/Apple_App_Store-000000?style=for-the-badge&logo=apple&logoColor=white" alt="Apple App Store"/></a>&nbsp;
  <a href="https://play.google.com/store/apps/details?id=com.art4muslim.maq" target="_blank"><img src="https://img.shields.io/badge/Google_Play_Store-34A853?style=for-the-badge&logo=android&logoColor=white" alt="Google Play Store"/></a>&nbsp;
  <a href="https://maqadhina.com/" target="_blank"><img src="https://img.shields.io/badge/Website-4285F4?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Website"/></a>
</p>

</details>

---

<!-- ──────────────── Matlobak ──────────────── -->

<details open>
<summary><h3><img src="https://is1-ssl.mzstatic.com/image/thumb/Purple211/v4/19/94/63/19946399-b483-0a1d-29a4-66c2d251878a/AppIcon-1x_U007emarketing-0-7-0-85-220-0.png/400x400ia-75.webp" width="28" style="border-radius: 6px;" /> Matlobak</h3></summary>

> A unique online marketplace displaying all new and used goods in Riyadh 🇸🇦  
> Whether you are a seller or buyer, the app provides the best experience for you 👌

<p>
  <a href="https://apps.apple.com/us/app/%D9%85%D8%B7%D9%84%D9%88%D8%A8%D9%83/id6608978782" target="_blank"><img src="https://img.shields.io/badge/Apple_App_Store-000000?style=for-the-badge&logo=apple&logoColor=white" alt="Apple App Store"/></a>&nbsp;
  <a href="https://play.google.com/store/apps/details?id=com.art4muslim.matlobk" target="_blank"><img src="https://img.shields.io/badge/Google_Play_Store-34A853?style=for-the-badge&logo=android&logoColor=white" alt="Google Play Store"/></a>
</p>

</details>

---

<!-- ──────────────── Hasry ──────────────── -->

<details open>
<summary><h3><img src="https://play-lh.googleusercontent.com/Z1Lv2_v9lwFDMwePfT7nozq9V5cBNHgcAK16fzOj6jbAt5jmaQojfWkHHgqn-9nN6ttRKlLJx2o7qgqsq-yg=w480-h960-rw" width="28" style="border-radius: 6px;" /> Hasry</h3></summary>

> Serving the educational sector in Riyadh, Saudi Arabia 🇸🇦  
> Integrated solutions for managers, agents, teachers, and students — connecting everyone to provide and receive educational services easily and from anywhere.

<p>
  <a href="" target="_blank"><img src="https://img.shields.io/badge/Apple_App_Store-000000?style=for-the-badge&logo=apple&logoColor=white" alt="Apple App Store"/></a>&nbsp;
  <a href="https://play.google.com/store/apps/details?id=com.hasry.tkwin" target="_blank"><img src="https://img.shields.io/badge/Google_Play_Store-34A853?style=for-the-badge&logo=android&logoColor=white" alt="Google Play Store"/></a>
</p>

</details>

<!-- ═══════════════ END OF LEGACY CARDS ═══════════════ -->

<br/>

## Stack & toolkit

<p>
  <b>Mobile</b><br/>
  <img src="https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white" alt="Flutter" />
  <img src="https://img.shields.io/badge/Dart-0175C2?style=flat-square&logo=dart&logoColor=white" alt="Dart" />
  <img src="https://img.shields.io/badge/Kotlin-7F52FF?style=flat-square&logo=kotlin&logoColor=white" alt="Kotlin" />
  <img src="https://img.shields.io/badge/Android-3DDC84?style=flat-square&logo=android&logoColor=white" alt="Android" />
  <img src="https://img.shields.io/badge/iOS-000000?style=flat-square&logo=apple&logoColor=white" alt="iOS" />
</p>

<p>
  <b>Architecture & state</b><br/>
  <img src="https://img.shields.io/badge/Clean_Architecture-374151?style=flat-square" alt="Clean Architecture" />
  <img src="https://img.shields.io/badge/SOLID-374151?style=flat-square" alt="SOLID" />
  <img src="https://img.shields.io/badge/MVVM-374151?style=flat-square" alt="MVVM" />
  <img src="https://img.shields.io/badge/Bloc_%C2%B7_Cubit-374151?style=flat-square" alt="Bloc · Cubit" />
</p>

<p>
  <b>Backend, data & integrations</b><br/>
  <img src="https://img.shields.io/badge/REST_APIs-374151?style=flat-square" alt="REST APIs" />
  <img src="https://img.shields.io/badge/GraphQL-E10098?style=flat-square&logo=graphql&logoColor=white" alt="GraphQL" />
  <img src="https://img.shields.io/badge/Firebase-FFCA28?style=flat-square&logo=firebase&logoColor=black" alt="Firebase" />
  <img src="https://img.shields.io/badge/Supabase-3FCF8E?style=flat-square&logo=supabase&logoColor=white" alt="Supabase" />
  <img src="https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white" alt="SQLite" />
  <img src="https://img.shields.io/badge/Paymob-374151?style=flat-square" alt="Paymob payments" />
  <img src="https://img.shields.io/badge/Fawry-374151?style=flat-square" alt="Fawry payments" />
  <img src="https://img.shields.io/badge/Fawaterak-374151?style=flat-square" alt="Fawaterak payments" />
  <img src="https://img.shields.io/badge/Google_Maps-374151?style=flat-square" alt="Google Maps" />
  <img src="https://img.shields.io/badge/Push_Notifications-374151?style=flat-square" alt="Push Notifications" />
  <img src="https://img.shields.io/badge/In--App_Purchases-374151?style=flat-square" alt="In-App Purchases" />
  <img src="https://img.shields.io/badge/Deep_Linking-374151?style=flat-square" alt="Deep Linking" />
  <img src="https://img.shields.io/badge/Real--time_video_%26_chat-374151?style=flat-square" alt="Real-time video and chat" />
</p>

<p>
  <b>Quality & delivery</b><br/>
  <img src="https://img.shields.io/badge/Sentry-362D59?style=flat-square&logo=sentry&logoColor=white" alt="Sentry" />
  <img src="https://img.shields.io/badge/Firebase_Analytics-FFCA28?style=flat-square&logo=firebase&logoColor=black" alt="Firebase Analytics" />
  <img src="https://img.shields.io/badge/Firebase_App_Distribution-FFCA28?style=flat-square&logo=firebase&logoColor=black" alt="Firebase App Distribution" />
  <img src="https://img.shields.io/badge/Git_%26_GitHub-F05032?style=flat-square&logo=git&logoColor=white" alt="Git and GitHub" />
  <img src="https://img.shields.io/badge/Jira-0052CC?style=flat-square&logo=jira&logoColor=white" alt="Jira" />
  <img src="https://img.shields.io/badge/Postman-FF6C37?style=flat-square&logo=postman&logoColor=white" alt="Postman" />
  <img src="https://img.shields.io/badge/Figma-F24E1E?style=flat-square&logo=figma&logoColor=white" alt="Figma" />
  <img src="https://img.shields.io/badge/App_Store_publishing-374151?style=flat-square" alt="App Store publishing" />
  <img src="https://img.shields.io/badge/Google_Play_publishing-374151?style=flat-square" alt="Google Play publishing" />
  <img src="https://img.shields.io/badge/AppGallery_publishing-374151?style=flat-square" alt="AppGallery publishing" />
</p>

<p>
  <b>AI-native workflow</b><br/>
  <img src="https://img.shields.io/badge/Claude-D97757?style=flat-square&logo=claude&logoColor=white" alt="Claude" />
  <img src="https://img.shields.io/badge/Claude_Code-1F2937?style=flat-square&logo=claude&logoColor=white" alt="Claude Code" />
  <img src="https://img.shields.io/badge/AI--assisted_development-374151?style=flat-square" alt="AI-assisted development" />
  <img src="https://img.shields.io/badge/AI_features_in_production-374151?style=flat-square" alt="AI features in production" />
</p>

<p>
  <b>Real-device test lab:</b> every release is verified on current flagship hardware, the latest iPhone, Samsung Galaxy and Google Pixel, from a MacBook Pro (2024).
</p>

<br/>

## Teaching

<p>
  <b>Mobile App Instructor, Flutter</b> &nbsp;·&nbsp; Ministry of Communications and Information Technology (MCIT), <a href="https://debi.gov.eg/">DEBI</a> program &nbsp;·&nbsp; Sep – Nov 2025<br/>
  Trained a cohort of students to start their careers as professional Flutter developers.
</p>

<br/>

## Contact

<p>
  📱 <b>WhatsApp:</b> <a href="https://wa.me/+201090039341">+20 109 003 9341</a><br/>
  📧 <b>Email:</b> <a href="mailto:Muh.Marwanhoo@gmail.com">Muh.Marwanhoo@gmail.com</a><br/>
  💼 <b>LinkedIn:</b> <a href="https://linkedin.com/in/marwanhoo">linkedin.com/in/marwanhoo</a><br/>
  🔗 <b>All links:</b> <a href="https://marwanhoo.bio.link/">marwanhoo.bio.link</a>
</p>
