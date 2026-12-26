# Las Vegas Convention Calendar (open data)

[![DOI](https://zenodo.org/badge/github/1457524232.svg)](https://doi.org/10.5281/zenodo.25074445)

Official dates, venues and source links for **114 Las Vegas trade shows and conventions** (CES, SEMA Show, NAB Show, AWS re:Invent, Black Hat USA, DEF CON, JCK, MAGIC, World of Concrete, CONEXPO-CON/AGG and more). Every entry was checked against the show's official website; unverifiable dates are left out.

- **Interactive calendar** (search, filter by month/industry, add to calendar): https://vegasteamretreat.com/tools/convention-calendar
- **Conventions this week:** https://vegasteamretreat.com/conventions/this-week
- **Statistics** (busiest months, biggest shows by attendance): https://vegasteamretreat.com/conventions/stats
- **Live data:** [JSON](https://vegasteamretreat.com/data/conventions.json) · [ICS feed](https://vegasteamretreat.com/data/conventions.ics) (subscribe in Google Calendar, Outlook or Apple Calendar)

Last verified: 2026-11-13. The live URLs above are the source of truth; this repository mirrors them.

## Files

| File | Format |
| --- | --- |
| [`data/conventions.json`](data/conventions.json) | JSON: slug, name, edition, industry, flagship, startDate, endDate (inclusive), venue, officialUrl, sourceUrl, audience, sourceNote |
| [`data/conventions.ics`](data/conventions.ics) | iCalendar, all-day events (DTEND exclusive) |
| [`data/las-vegas-conventions-2027.csv`](data/las-vegas-conventions-2027.csv) | v2.0.0: RFC 4180 CSV, 106 shows in 2027 (slug, name, edition, industry, flagship, start_date, end_date, venue, official_url, vtr_guide_url) |
| [`data/las-vegas-conventions-2027.json`](data/las-vegas-conventions-2027.json) | v2.0.0: JSON, the same 106 shows in 2027 with metadata, official URLs and guide links |

## 2027 edition (v2.0.0)

Release v2.0.0 adds a 2027-only edition: **106 Las Vegas trade shows and conventions in 2027**, each taken from the organizer's official website. The v1.0.0 files above (`data/conventions.json` and `data/conventions.ics`, 114 shows across 2026–2027) are unchanged, so anything already using them keeps working.

- Interactive calendar: https://vegasteamretreat.com/tools/convention-calendar
- Live JSON feed: https://vegasteamretreat.com/data/conventions.json
- Live ICS feed: https://vegasteamretreat.com/data/conventions.ics

Shows per month in 2027: January 11, February 13, March 20, April 11, May 11, June 13, July 4, August 3, September 10, October 5, November 4, December 1.

Team housing guides for the Q1 2027 flagship shows:

- CES 2027 (Jan 6–9, 2027): [CES 2027 map](https://vegasteamretreat.com/conventions/ces-2027-map) and [CES 2027 guide](https://vegasteamretreat.com/conventions/ces-2027-guide)
- World of Concrete 2027 (Jan 18–21, 2027): [World of Concrete 2027 hotels](https://vegasteamretreat.com/conventions/world-of-concrete-2027-hotels)
- SHOT Show 2027 (Jan 19–22, 2027): [SHOT Show 2027 hotels](https://vegasteamretreat.com/conventions/shot-show-2027-hotels)

## Upcoming shows

| Dates | Show | Venue | Industry |
| --- | --- | --- | --- |
| 2026-11-15 – 2026-11-18 | [HLTH USA 2026](https://www.hlth.com/) | — | Healthcare |
| 2026-11-16 – 2026-11-19 | [ISSA Show North America 2026](https://www.issashow.com/) | Mandalay Bay Convention Center | Other |
| 2026-11-16 – 2026-11-19 | [RE+ 2026](https://www.re-plus.events/) | Las Vegas Convention Center | Energy |
| 2026-11-17 – 2026-11-19 | [Wedding MBA 2026](https://weddingmba.com/) | Las Vegas Convention Center | Other |
| 2026-11-30 – 2026-12-04 | [AWS re:Invent 2026](https://reinvent.awsevents.com/) | Multiple venues including Caesars Forum, Caesars Palace, MGM Grand, The Venetian and Wynn | Technology |
| 2026-12-01 – 2026-12-04 | [MJBizCon 2026](https://mjbizcon.com/) | Las Vegas Convention Center | Other |
| 2026-12-02 – 2026-12-08 | [LDI (Live Design International) 2026](https://www.ldishow.com/) | Las Vegas Convention Center, West Hall | Media & Entertainment |
| 2026-12-07 – 2026-12-09 | [Gartner Identity & Access Management Summit 2026](https://www.gartner.com/en/conferences/na/identity-access-management-us) | Caesars Forum | Cybersecurity |
| 2026-12-07 – 2026-12-10 | [Irrigation Show and Education Week 2026](https://www.irrigation.org/) | — | Other |
| 2026-12-08 – 2026-12-10 | [Gartner IT Infrastructure, Operations & Cloud Strategies Conference 2026](https://www.gartner.com/en/conferences/na/infrastructure-operations-cloud-us) | The Venetian | Technology |
| 2026-12-08 – 2026-12-10 | [Groundwater Week 2026](https://groundwaterweek.com/) | Las Vegas Convention Center | Other |
| 2026-12-11 – 2026-12-13 | [A4M Longevity Fest 2026](https://www.a4m.com/) | — | Healthcare |
| 2027-01-06 – 2027-01-09 | [CES 2027](https://www.ces.tech/) | Multiple venues across Las Vegas (see official site) | Technology |
| 2027-01-11 – 2027-01-14 | [The PPAI Expo 2027](https://expo.ppai.org/) | Mandalay Bay Convention Center | Consumer Products |
| 2027-01-14 – 2027-01-16 | [NADL Vision 21 2027](https://www.nadl.org/vision-21) | Caesars Palace | Healthcare |
| 2027-01-19 – 2027-01-21 | [World of Concrete 2027](https://www.worldofconcrete.com/) | Las Vegas Convention Center | Construction |
| 2027-01-19 – 2027-01-22 | [SHOT Show 2027](https://shotshow.org/) | Venetian Expo + Caesars Forum | Other |
| 2027-01-24 – 2027-01-28 | [Las Vegas Market Winter 2027](https://www.lasvegasmarket.com/) | World Market Center Las Vegas | Consumer Products |
| 2027-01-26 – 2027-01-28 | [Affiliate Summit West 2027](https://www.affiliatesummit.com/) | Caesars Forum | Technology |
| 2027-01-31 – 2027-02-02 | [The NGA Show 2027](https://www.thengashow.com/) | MGM Grand Conference Center | Consumer Products |
| 2027-02-02 – 2027-02-04 | [The International Surface Event (TISE) 2027](https://www.intlsurfaceevent.com/) | Mandalay Bay Convention Center | Construction |
| 2027-02-02 – 2027-02-04 | [Kitchen & Bath Industry Show (KBIS) 2027](https://www.kbis.com/) | — | Construction |
| 2027-02-02 – 2027-02-04 | [NAHB International Builders' Show (IBS) 2027](https://www.buildersshow.com/) | — | Construction |
| 2027-02-08 – 2027-02-10 | [Manifest: The Future of Logistics 2027](https://manife.st/) | The Venetian | Technology |
| 2027-02-15 – 2027-02-17 | [WWIN (Womenswear In Nevada) February 2027](https://www.wwinshow.com/) | The Expo at World Market Center | Fashion & Retail |
| 2027-02-16 – 2027-02-18 | [MAGIC Las Vegas February 2027](https://www.magicfashionevents.com/en/las-vegas.html) | Las Vegas Convention Center | Fashion & Retail |
| 2027-02-16 – 2027-02-18 | [International Roofing Expo 2027](https://www.theroofingexpo.com/) | Las Vegas Convention Center, West Hall | Construction |
| 2027-02-16 – 2027-02-18 | [OFFPRICE Show February 2027](https://offpriceshow.com/) | Las Vegas Convention Center | Fashion & Retail |
| 2027-02-22 – 2027-02-24 | [Fintech Meetup 2027](https://www.fintechmeetup.com/) | The Venetian | Finance |
| 2027-02-22 – 2027-02-24 | [IFA Annual Convention 2027](https://www.franchise.org/annual-convention/) | Mandalay Bay Convention Center | Other |
| 2027-02-25 – 2027-02-27 | [Parker Seminars Las Vegas 2027](https://www.parkerseminars.com/) | Caesars Forum | Healthcare |
| 2027-02-28 – 2027-03-03 | [WVC Annual Conference 2027](https://viticusgroup.org/wvc-annual-conference/) | Mandalay Bay Convention Center | Healthcare |
| 2027-02-28 – 2027-03-04 | [WPPI (Wedding & Portrait Photographers International) 2027](https://www.wppiexpo.com/) | The Rio | Media & Entertainment |
| 2027-03-01 – 2027-03-04 | [ICBA LIVE 2027](https://www.icba.org/live) | Fontainebleau Las Vegas | Finance |
| 2027-03-01 – 2027-03-03 | [EV Charging Summit & Expo 2027](https://www.terrapinn.com/exhibition/evchargingsummit/index.stm) | Caesars Forum | Energy |
| 2027-03-02 – 2027-03-04 | [ASD Market Week March 2027](https://asdonline.com/) | Las Vegas Convention Center (North & Central Halls) | Consumer Products |
| 2027-03-03 – 2027-03-06 | [AAOS Annual Meeting 2027](https://www.aaos.org/annual) | Venetian Convention & Expo Center | Healthcare |
| 2027-03-03 – 2027-03-05 | [ISPA Conference & Expo 2027](https://experienceispa.com/) | Mandalay Bay | Hospitality |
| 2027-03-08 – 2027-03-11 | [IWCE (International Wireless Communications Expo) 2027](https://www.iwceexpo.com/) | Las Vegas Convention Center, North Hall | Technology |
| 2027-03-08 – 2027-03-10 | [HumanX 2027](https://www.humanx.co/) | Mandalay Bay | Technology |
| 2027-03-09 – 2027-03-10 | [Hardlines Supplier Event (formerly National Hardware Show) 2027](https://www.nationalhardwareshow.com/) | Las Vegas Convention Center | Consumer Products |
| 2027-03-10 – 2027-03-13 | [Vision Expo West 2027](https://west.visionexpo.com/) | The Venetian Expo | Healthcare |
| 2027-03-15 – 2027-03-18 | [Light + Intelligent Building North America (formerly LightFair) 2027](https://www.lightfair.com/) | — | Construction |
| 2027-03-15 – 2027-03-18 | [Channel Partners Conference & Expo 2027](https://www.channelpartnersconference.com/) | The Venetian | Technology |
| 2027-03-15 – 2027-03-18 | [Amusement Expo International 2027](https://www.amusementexpo.org/) | Las Vegas Convention Center | Media & Entertainment |
| 2027-03-15 – 2027-03-17 | [MURTEC 2027](https://www.murtec.com/) | Caesars Palace | Food & Beverage |
| 2027-03-15 – 2027-03-17 | [ICE Experience 2027](https://mortgagetech.ice.com/experience) | Wynn Las Vegas | Finance |
| 2027-03-22 – 2027-03-24 | [Bar & Restaurant Expo 2027](https://www.barandrestaurantexpo.com/) | Las Vegas Convention Center | Hospitality & Food |
| 2027-03-22 – 2027-03-24 | [Shoptalk Spring 2027](https://spring.shoptalk.com/) | — | Fashion & Retail |
| 2027-03-29 – 2027-04-01 | [Nutanix .NEXT 2027](https://www.nutanix.com/next) | — | Technology |
| 2027-03-30 – 2027-04-02 | [ISA Sign Expo 2027](https://www.signexpo.org/) | Mandalay Bay Convention Center | Manufacturing & Packaging |
| 2027-03-30 – 2027-04-02 | [Inside Self Storage World Expo 2027](https://www.issworldexpo.com/) | Caesars Forum Conference Center | Real Estate |
| 2027-04-04 – 2027-04-07 | [NAB Show 2027](https://www.nabshow.com/) | Las Vegas Convention Center | Media & Entertainment |
| 2027-04-05 – 2027-04-09 | [ISC West 2027](https://www.iscwest.com/) | The Venetian Expo | Security |
| 2027-04-12 – 2027-04-15 | [CinemaCon 2027](https://www.cinemacon.com/) | Caesars Palace | Media & Entertainment |
| 2027-04-13 – 2027-04-15 | [International Pizza Expo 2027](https://www.pizzaexpo.com/) | Las Vegas Convention Center | Hospitality & Food |
| 2027-04-13 – 2027-04-15 | [Google Cloud Next 2027](https://cloud.withgoogle.com/next) | Mandalay Bay Convention Center | Technology |
| 2027-04-15 – 2027-04-18 | [The Medical Spa Show 2027](https://www.medicalspashow.com/) | Wynn Las Vegas | Healthcare |
| 2027-04-19 – 2027-04-22 | [Indian Gaming Tradeshow & Convention 2027](https://www.indiangamingtradeshow.com/) | Las Vegas Convention Center | Gaming |
| 2027-04-19 – 2027-04-21 | [TRANSACT 2027](https://transactshow.com/) | Mandalay Bay | Finance |
| 2027-04-27 – 2027-04-30 | [Multi-Unit Franchising Conference 2027](https://www.multiunitfranchisingconference.com/) | Caesars Forum | Other |
| 2027-05-02 – 2027-05-05 | [The Car Wash Show 2027](https://thecarwashshow.com/) | Las Vegas Convention Center, North Hall | Automotive |
| 2027-05-03 – 2027-05-06 | [WasteExpo 2027](https://www.wasteexpo.com/) | Las Vegas Convention Center | Other |
| 2027-05-04 – 2027-05-05 | [HD Expo + Conference 2027](https://www.hdexpo.com/) | Mandalay Bay | Hospitality & Food |
| 2027-05-04 – 2027-05-06 | [ServiceNow Knowledge 2027](https://www.servicenow.com/events/knowledge.html) | — | Technology |
| 2027-05-04 – 2027-05-06 | [MAU Vegas 2027](https://www.mauvegas.com/) | Bellagio Las Vegas | Marketing |
| 2027-05-10 – 2027-05-13 | [Automate 2027](https://www.automateshow.com/) | Las Vegas Convention Center | Manufacturing |
| 2027-05-10 – 2027-05-13 | [VMware Explore 2027](https://www.vmware.com/explore) | Resorts World Las Vegas | Technology |
| 2027-05-17 – 2027-05-20 | [ACT Expo 2027](https://www.actexpo.com/) | Las Vegas Convention Center | Automotive |
| 2027-05-24 – 2027-05-27 | [Dell Technologies World 2027](https://www.delltechnologiesworld.com/) | — | Technology |
| 2027-05-25 – 2027-05-27 | [Brand Licensing Expo 2027](https://www.licensingexpo.com/) | Mandalay Bay | Licensing & Retail |
| 2027-06-02 – 2027-06-06 | [COUTURE 2027](https://thecoutureshow.com/) | Wynn Las Vegas | Jewelry & Watches |
| 2027-06-02 – 2027-06-04 | [EMS World Live 2027](https://www.hmpglobalevents.com/emsworldlive) | Caesars Forum | Healthcare |
| 2027-06-03 – 2027-06-07 | [AGTA GemFair Las Vegas 2027](https://agta.org/gemfair-las-vegas/) | The Venetian Expo | Jewelry & Watches |
| 2027-06-04 – 2027-06-07 | [JCK 2027](https://lasvegas.jckonline.com/) | The Venetian Expo | Jewelry & Watches |
| 2027-06-06 – 2027-06-10 | [Cisco Live US 2027](https://www.ciscolive.com/us.html) | — | Technology |
| 2027-06-07 – 2027-06-10 | [AICPA & CIMA ENGAGE 2027](https://aicpaengage.com/) | ARIA Resort & Casino | Finance |
| 2027-06-10 – 2027-06-11 | [AHIP 2027 2027](https://www.ahip.org/future-conferences) | — | Healthcare |
| 2027-06-12 – 2027-06-14 | [Be+Well | Beauty and Wellness Show (IBS + IECSC Las Vegas) 2027](https://www.bewellshowlasvegas.com/) | Las Vegas Convention Center | Consumer Products |
| 2027-06-14 – 2027-06-17 | [Zscaler Zenith Live (Americas) 2027](https://www.zscaler.com/events/zenith-live) | ARIA Las Vegas Resort | Cybersecurity |
| 2027-06-21 – 2027-06-24 | [HPE Discover 2027](https://www.hpe.com/us/en/discover.html) | — | Technology |
| 2027-06-27 – 2027-07-01 | [Bowl Expo 2027](https://bowlexpo.com/) | Westgate Las Vegas Resort & Casino | Other |
| 2027-06-28 – 2027-07-01 | [Identiverse 2027](https://identiverse.com/) | Mandalay Bay | Cybersecurity |
| 2027-07-13 – 2027-07-15 | [Cosmoprof North America Las Vegas 2027](https://cosmoprofnorthamerica.com/las-vegas/) | Mandalay Bay Convention Center | Beauty & Wellness |
| 2027-07-13 – 2027-07-15 | [AWFS Fair 2027](https://www.awfsfair.org/) | Las Vegas Convention Center, West Hall | Manufacturing & Packaging |
| 2027-07-15 – 2027-07-18 | [The Clean Show 2027](https://the-clean-show.us.messefrankfurt.com/us/en.html) | — | Other |
| 2027-07-31 – 2027-08-05 | [Black Hat USA 2027](https://www.blackhat.com/) | Mandalay Bay Convention Center | Cybersecurity |
| 2027-08-02 – 2027-08-05 | [Ai4 2027](https://ai4.com/vegas/) | The Venetian | Technology |
| 2027-08-05 – 2027-08-08 | [DEF CON 35](https://defcon.org/) | Las Vegas Convention Center | Cybersecurity |
| 2027-08-11 – 2027-08-13 | [SuperZoo 2027](https://www.superzoo.org/) | Mandalay Bay Convention Center, Halls A-F | Consumer Products |
| 2027-09-07 – 2027-09-09 | [Commercial UAV Expo 2027](https://www.expouav.com/) | Caesars Forum | Technology |
| 2027-09-07 – 2027-09-10 | [CEDIA Expo 2027](https://cediaexpo.com/) | — | Technology |
| 2027-09-12 – 2027-09-15 | [TravCon 2027](https://www.travcon.org/) | Paris Las Vegas | Healthcare |
| 2027-09-13 – 2027-09-15 | [Groceryshop 2027](https://groceryshop.com/) | Mandalay Bay | Fashion & Retail |
| 2027-09-14 – 2027-09-16 | [PRINTING United Expo 2027](https://www.printingunited.com/) | Las Vegas Convention Center, North & Central Halls | Manufacturing & Packaging |
| 2027-09-27 – 2027-09-29 | [PACK EXPO Las Vegas 2027](https://www.packexpolasvegas.com/) | Las Vegas Convention Center | Manufacturing & Packaging |
| 2027-09-27 – 2027-09-30 | [Global Gaming Expo (G2E) 2027](https://www.globalgamingexpo.com/) | The Venetian Expo | Gaming |
| 2027-09-28 – 2027-09-30 | [IMEX America 2027](https://www.imexamerica.com/) | Mandalay Bay | Hospitality |
| 2027-09-28 – 2027-09-30 | [Oktane 2027](https://www.okta.com/oktane/) | Caesars Forum | Cybersecurity |
| 2027-10-06 – 2027-10-08 | [Las Vegas Souvenir & Resort Gift Show 2027](https://www.lvsouvenirshow.com/) | Las Vegas Convention Center, South Hall | Consumer Products |
| 2027-10-18 – 2027-10-21 | [Oracle AI World 2027](https://www.oracle.com/ai-world/) | — | Technology |
| 2027-10-19 – 2027-10-21 | [Money20/20 USA 2027](https://us.money2020.com/) | Las Vegas Convention Center and Resorts World | Finance & Fintech |
| 2027-10-19 – 2027-10-21 | [NBAA Business Aviation Convention & Exhibition (NBAA-BACE) 2027](https://nbaa.org/events/2027-nbaa-business-aviation-convention-exhibition-nbaa-bace/) | — | Other |
| 2027-10-26 – 2027-10-28 | [HR Technology Conference & Exposition 2027](https://www.hrtechnologyconference.com/) | Mandalay Bay | Technology |
| 2027-11-02 – 2027-11-05 | [SEMA Show 2027](https://www.semashow.com/) | Las Vegas Convention Center | Automotive |
| 2027-11-02 – 2027-11-04 | [AAPEX 2027](https://www.aapexshow.com/) | The Venetian Expo and Caesars Forum (2026 venues; 2027 venue to be confirmed) | Automotive |
| 2027-11-12 – 2027-11-15 | [AAO 2027 (American Academy of Ophthalmology) 2027](https://www.aao.org/annual-meeting) | Venetian Expo & Hotel | Healthcare |
| 2027-11-15 – 2027-11-19 | [SupplySide Global 2027](https://www.supplysideglobal.com/) | Mandalay Bay | Food & Beverage |
| 2027-12-05 – 2027-12-08 | [ASHP Midyear Clinical Meeting and Exhibition 2027](https://www.ashp.org/midyear) | — | Healthcare |
| 2028-09-26 – 2028-09-28 | [MINExpo INTERNATIONAL 2028](https://www.minexpo.com/) | Las Vegas Convention Center | Other |
| 2029-03-13 – 2029-03-17 | [CONEXPO-CON/AGG 2029](https://www.conexpoconagg.com/) | Las Vegas Convention Center | Construction |

### Dates to be confirmed

- [Adobe Summit](https://business.adobe.com/summit/adobe-summit.html)
- [ICSC LAS VEGAS](https://www.icsc.com/attend-and-learn/events/all-events/icsc-las-vegas-2027)
- [ITC Vegas (InsureTech Connect)](https://itcvegas.com/)

## License and citation

Data: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Please credit **Vegas Team Retreat** with a link to https://vegasteamretreat.com/tools/convention-calendar.

## Citation

Archived on Zenodo: [DOI 10.5281/zenodo.25074445](https://doi.org/10.5281/zenodo.25074445) (release v1.0.0).

```
Vegas Team Retreat (2026). Las Vegas Convention Calendar 2026–2027 Open Dataset (v1.0.0) [Data set]. Zenodo. https://doi.org/10.5281/zenodo.25074445
```

```
Vegas Team Retreat. Las Vegas Convention Calendar (open data). https://vegasteamretreat.com/tools/convention-calendar
```

Corrections: open an issue with a link to the official source.

## About

Maintained by [Vegas Team Retreat](https://vegasteamretreat.com), a collection of private Las Vegas homes for company teams attending conventions, offsites and retreats. Team housing guides for each flagship show: https://vegasteamretreat.com/conventions
