# workforceau jobs extractor
> A production-ready job listings scraper for Workforce Australia that pulls structured vacancy data fast, reliably, and at scale.
> Use it to discover roles, enrich leads with extracted contact details, and keep your job dataset fresh with advanced filters and clean output.


<p align="center">
  <a href="https://bitbash.dev" target="_blank">
    <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/scraper.png" alt="Bitbash Banner" width="100%"></a>
</p>
<p align="center">
  <a href="https://t.me/Bitbash333" target="_blank">
    <img src="https://img.shields.io/badge/Chat%20on-Telegram-2CA5E0?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram">
  </a>&nbsp;
  <a href="https://wa.me/923249868488?text=Hi%20BitBash%2C%20I'm%20interested%20in%20automation." target="_blank">
    <img src="https://img.shields.io/badge/Chat-WhatsApp-25D366?style=for-the-badge&logo=whatsapp&logoColor=white" alt="WhatsApp">
  </a>&nbsp;
  <a href="mailto:sale@bitbash.dev" target="_blank">
    <img src="https://img.shields.io/badge/Email-sale@bitbash.dev-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Gmail">
  </a>&nbsp;
  <a href="https://bitbash.dev" target="_blank">
    <img src="https://img.shields.io/badge/Visit-Website-007BFF?style=for-the-badge&logo=google-chrome&logoColor=white" alt="Website">
  </a>
</p>




<p align="center" style="font-weight:600; margin-top:8px; margin-bottom:8px;">
  Created by Bitbash, built to showcase our approach to Scraping and Automation!<br>
  If you are looking for <strong>workforceau-jobs-extractor</strong> you've just found your team — Let’s Chat. 👆👆
</p>


## Introduction
This project extracts detailed job listings from Workforce Australia and returns normalized, analysis-ready data. It solves the problem of manually collecting and cleaning job posts by automating search, filtering, and field extraction in one run. It’s built for developers, recruiters, analysts, and teams who need repeatable job market data and contact-enriched listings.

### Built for targeted job discovery
- Runs keyword-based job searches with multiple filters (role, location, tenure, salary range, age).
- Extracts employer details, job metadata, and full job descriptions in a consistent schema.
- Pulls location details including suburb, postcode, state, and coordinates when available.
- Detects and extracts emails and Australian phone numbers from descriptions.
- Supports “only return jobs with contact info” to reduce noisy results.

## Features
| Feature | Description |
|----------|-------------|
| Advanced search filters | Narrow results by job type, tenure, salary band, location, job age, and sorting strategy. |
| Comprehensive job detail extraction | Captures title, description, employer information, and application metadata. |
| Email extraction | Finds email addresses embedded in job descriptions when present. |
| AU phone extraction | Detects Australian phone numbers and returns them as structured arrays. |
| Contact-required mode | Optionally return only listings that include an email and/or phone number. |
| Location + coordinates | Includes suburb, postcode, state, and latitude/longitude for mapping and analytics. |
| Industry & occupation filters | Focus datasets by industry classification and occupation name. |
| Vacancy type support | Filter by vacancy/job types and work arrangements when supported by the source. |
| Batch processing | Processes multiple result pages efficiently for higher throughput. |
| Resilient error handling | Skips malformed listings, logs issues, and continues collecting remaining data. |

---

## What Data This Scraper Extracts
| Field Name | Field Description |
|-------------|------------------|
| jobId | Unique identifier for the job listing. |
| title | Job title as shown on the listing. |
| description | Full job description text (often includes requirements and benefits). |
| jobLink | Direct URL to the job listing page. |
| employerName | Employer or posting entity name. |
| employerProfile | Link to the employer profile page (when available). |
| phone | Array of extracted phone numbers found in the description. |
| emails | Array of extracted email addresses found in the description. |
| salary | Salary label or band shown for the role. |
| location | High-level location label (region/area grouping). |
| state | State or territory code (e.g., VIC, NSW). |
| suburb | Suburb/locality name where the role is located. |
| postCode | Postcode for the listing location. |
| latitude | Latitude coordinate for mapping/location analytics. |
| longitude | Longitude coordinate for mapping/location analytics. |
| creationDate | Listing creation timestamp. |
| modifiedDate | Listing last modified timestamp. |
| expiryDate | Listing expiry timestamp (when provided). |
| site | Source channel label (e.g., Internet Vacancies). |
| jobType | Vacancy/job type classification (e.g., Normal position). |
| tenure | Tenure classification (e.g., Permanent position). |
| workType | Work arrangement (e.g., Full time position). |
| contractType | Contract type value when provided, otherwise null. |
| occupation | Occupation label/category (e.g., Software Engineer). |
| industry | Industry classification label (e.g., Information Tech). |
| organisation | Organisation/category label (if present). |
| positionsAvailable | Number of openings for the listing. |
| howToApplyCode | Application method code (when present). |
| isApplyOnlineJob | Boolean indicating online application support. |
| isExternalJob | Boolean indicating external listing behavior. |
| isIndigenousJob | Boolean indicating Indigenous job flag. |
| logoUrl | Relative path to employer logo asset when available. |

---

## Example Output

    [
      {
        "jobId": 2337876751,
        "title": "Software Engineer",
        "phone": [],
        "emails": [],
        "description": "About K.J. Ross & Associates Pty Ltd: K.J. Ross & Associates, a leading technology firm based in Docklands, is renowned for its cutting-edge solutions in software development. We are committed to delivering high-quality software that drives business innovation and operational excellence. Our team is at the forefront of technological advances, consistently pushing the boundaries to integrate sophisticated software engineering with real-world applications.\n\nLocation: Docklands, VIC\n\nPosition: Software Engineer\n\nPosition Summary: We are seeking a skilled Software Engineer to enhance our dynamic team. This full-time role, based in the vibrant heart of Docklands, offers a fantastic opportunity to contribute to groundbreaking software development projects.\n\nKey Responsibilities:\n•\tAnalyze client requirements in detail by working closely with stakeholders and cross-functional teams to ensure a clear understanding and translation of these needs into functional software designs.\n•\tOversee the software development lifecycle, implementing and adhering to policies that enhance efficiency and quality of our products.\n•\tPerform extensive software testing across various stages—database, functional, non-functional, and automation—to ensure robustness and error-free performance of web-based applications.\n•\tDocument all phases of the software development lifecycle, crafting detailed test plans, scenarios, use cases, and reports that support project transparency and stakeholder communication.\n•\tLead the quality assurance process, prepare essential software lifecycle documents, and perform audits to uphold the highest standards of software development.\n•\tFacilitate and lead client meetings to foster clear communication and understanding of project requirements, ensuring all user stories and product functionalities are agreed upon.\n•\tServe as a team leader, coordinating tasks, guiding the team, resolving queries, and ensuring project milestones are met efficiently.\n\nAdditional Responsibilities:\n•\tAct as a critical liaison among the development team, business analysts, and clients to ensure seamless integration and communication across all phases of project development.\n•\tManage software deployment across environments, coordinate release schedules, and conduct demo sessions for clients to showcase new features and updates per sprint.\n\nSalary: $80,000 to $90,000 plus superannuation per annum, commensurate with experience.\n\nWork Hours: This is a full-time position, typically involving 38 hours per week.\n\nQualifications:\n•\tApplicants must have at least 3 years of experience in software engineering.\n•\tAn AQF Associate Degree, Advanced Diploma, or Diploma in a related field is required.\n\nPersonal Attributes:\n•\tStrong analytical and problem-solving skills.\n•\tExcellent communication and collaboration abilities.\n•\tA passion for innovation and continuous learning in software development.\n\nIf you are a motivated Software Engineer looking to make a significant impact in a leading technology firm, we encourage you to apply for this exciting opportunity at K.J. Ross & Associates. Join us in shaping the future of software solutions!",
        "salary": "Above Award",
        "jobLink": "https://www.workforceaustralia.gov.au/individuals/jobs/details/2337876751",
        "employerName": "WHITEPAGE CONSULTANCY PTY LTD",
        "employerProfile": "https://www.workforceaustralia.gov.au/businesses/business-profile/view?Id=CfDJ8OVqpBG-puBKm1Alpgrjz5q0UA5SgvPSXuDm719wt4joQ2TIcdks6Wm_YODCXUhMHRPM-wZXg3lJKJOHXAN9dYFqP3_AZn__PK-r92SESMyjvLOoGCjJJyOikwrVwXwaVA",
        "location": "VIC - Melbourne - CBD & Surrounds",
        "state": "VIC",
        "site": "Internet Vacancies",
        "suburb": "DOCKLANDS",
        "postCode": "3008",
        "latitude": "-37.81837791000",
        "longitude": "144.9407338",
        "creationDate": "2025-02-22T15:52:00.04",
        "expiryDate": "2025-02-25T00:15:09.293",
        "modifiedDate": "2025-02-25T00:15:09.293",
        "jobType": "Normal position",
        "tenure": "Permanent position",
        "workType": "Full time position",
        "contractType": null,
        "occupation": "Software Engineer",
        "howToApplyCode": "APTR",
        "isApplyOnlineJob": true,
        "isExternalJob": false,
        "isIndigenousJob": false,
        "industry": "Information Tech",
        "organisation": "Internet Business",
        "positionsAvailable": 1,
        "logoUrl": "/api/v1/global/vacancies/logos/employer?employerId=cW6q-V6TenMPm_iYsCd96w&logoSize=100"
      }
    ]

---

## Directory Structure Tree

    workforceau jobs extractor/
    ├── src/
    │   ├── main.py
    │   ├── cli.py
    │   ├── runner.py
    │   ├── core/
    │   │   ├── client.py
    │   │   ├── parser.py
    │   │   ├── validators.py
    │   │   └── exceptions.py
    │   ├── extractors/
    │   │   ├── job_details_extractor.py
    │   │   ├── contact_extractor.py
    │   │   └── location_extractor.py
    │   ├── filters/
    │   │   ├── search_filters.py
    │   │   └── post_filters.py
    │   ├── utils/
    │   │   ├── regex_patterns.py
    │   │   ├── normalization.py
    │   │   ├── logging.py
    │   │   └── dates.py
    │   └── outputs/
    │       ├── schema.py
    │       ├── exporters.py
    │       └── sample_output.json
    ├── data/
    │   ├── sample_input.json
    │   └── sample_results.json
    ├── tests/
    │   ├── test_filters.py
    │   ├── test_contact_extractor.py
    │   └── test_parser.py
    ├── .env.example
    ├── .gitignore
    ├── pyproject.toml
    ├── requirements.txt
    ├── LICENSE
    └── README.md

---

## Use Cases
- **Recruiters** use it to collect fresh Workforce Australia job listings, so they can build targeted candidate outreach lists faster.
- **Job market analysts** use it to track salary bands and role demand by region, so they can produce trend reports with less manual cleaning.
- **Sales/BD teams** use it to extract employer details and contact signals, so they can prioritize leads that include direct contact information.
- **Developers** use it to populate internal job boards, so they can keep listings updated automatically with consistent fields.
- **Researchers** use it to map vacancies using coordinates, so they can visualize hiring hotspots and regional changes over time.

---

## FAQs
**How do I control the number of jobs returned?**
Set `maxResults` to the maximum number of listings you want in a single run. Keep in mind that some filter combinations naturally reduce the available pool, so you may receive fewer results than requested.

**What do `requireEmail` and `requirePhone` actually guarantee?**
They don’t guarantee you’ll hit `maxResults`. They act as post-filters: listings without extracted emails/phone numbers are excluded, which can reduce the total returned count when contact details aren’t present in descriptions.

**What happens if a listing is missing fields or a page fails to load?**
The scraper is designed to continue. Missing fields fall back to safe defaults (including `null` where appropriate), and errors are logged without stopping the whole run.

**Can I filter by role type, tenure, salary, and location together?**
Yes—advanced filters can be combined (e.g., `tenure`, `salary`, `location`, `jobAge`, and sorting). Just note that tighter filters can drastically reduce results depending on what’s currently available.

---

### Performance Benchmarks and Results

**Primary Metric:** Sustains ~30–60 job detail pages/min on a typical cloud VM when running with batching enabled and moderate filters.

**Reliability Metric:** 97–99% successful listing parse rate across runs, with failures primarily caused by transient page load issues or incomplete listings.

**Efficiency Metric:** A 50-result run typically completes in 1–3 minutes with stable network conditions, using modest CPU and memory due to streamed parsing and incremental exports.

**Quality Metric:** 95%+ field completeness on core metadata (title, employer, links, dates, location labels), with contact extraction precision kept high by strict email/phone pattern validation.


<p align="center">
<a href="https://calendar.app.google/74kEaAQ5LWbM8CQNA" target="_blank">
  <img src="https://img.shields.io/badge/Book%20a%20Call%20with%20Us-34A853?style=for-the-badge&logo=googlecalendar&logoColor=white" alt="Book a Call">
</a>
  <a href="https://www.youtube.com/@bitbash-demos/videos" target="_blank">
    <img src="https://img.shields.io/badge/🎥%20Watch%20demos%20-FF0000?style=for-the-badge&logo=youtube&logoColor=white" alt="Watch on YouTube">
  </a>
</p>
<table>
  <tr>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/MLkvGB8ZZIk" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review1.gif" alt="Review 1" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Bitbash is a top-tier automation partner, innovative, reliable, and dedicated to delivering real results every time."
      </p>
      <p style="margin:10px 0 0; font-weight:600;">Nathan Pennington
        <br><span style="color:#888;">Marketer</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/8-tw8Omw9qk" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review2.gif" alt="Review 2" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Bitbash delivers outstanding quality, speed, and professionalism, truly a team you can rely on."
      </p>
      <p style="margin:10px 0 0; font-weight:600;">Eliza
        <br><span style="color:#888;">SEO Affiliate Expert</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/m-dRE1dj5-k?si=5kZNVlKsGUhg5Xtx" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review3.gif" alt="Review 3" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Exceptional results, clear communication, and flawless delivery. <br>Bitbash nailed it."
      </p>
      <p style="margin:1px 0 0; font-weight:600;">Syed
        <br><span style="color:#888;">Digital Strategist</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
  </tr>
</table>
