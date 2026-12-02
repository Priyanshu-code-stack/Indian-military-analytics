# Indian Armed Forces Analytics Dashboard

An interactive **Microsoft Power BI** project exploring a supplied Indian Armed Forces dataset through an overall dashboard and separate service-wise views for the **Indian Army, Indian Navy, and Indian Air Force**.

> **Project note:** This is an academic / portfolio analytics project. The source archive supplied for this repository does not establish that the dataset is an official Government of India or Ministry of Defence publication. Dashboard values should therefore be treated as project-dataset outputs, not as verified official personnel or operational statistics.

## Dashboard Preview

### Overall overview

![Indian Armed Forces Analytics - Overview](Assets/Dashboard-Previews/01-Overview-Dashboard.png)

### Service-wise dashboards

| Indian Army | Indian Navy |
|---|---|
| ![Indian Army dashboard](Assets/Dashboard-Previews/02-Indian-Army-Dashboard.png) | ![Indian Navy dashboard](Assets/Dashboard-Previews/03-Indian-Navy-Dashboard.png) |

### Indian Air Force

![Indian Air Force dashboard](Assets/Dashboard-Previews/04-Indian-Air-Force-Dashboard.png)

## Project Highlights

- Four dashboard views: overall overview, Army, Navy, and Air Force.
- Branch-wise and gender-based comparisons.
- Geographic exploration using posting area and state-of-origin fields.
- Analysis of rank, education qualification, recruitment year, and cadet type.
- Views covering awards, medical fitness, years of service, missions, and related service attributes.
- Dashboard filters / slicers for focused exploration, as visible in the supplied Power BI pages.
- Service-specific visual themes to make the four views easy to distinguish.

## Main Project Files

| File | Description |
|---|---|
| [`PowerBI/Indian_Military_Analytics.pbix`](PowerBI/Indian_Military_Analytics.pbix) | Main editable Power BI Desktop project. The dataset and report model are contained in this PBIX file. |
| [`Docs/Indian_Military_Analytics_Project_Report.pdf`](Docs/Indian_Military_Analytics_Project_Report.pdf) | Academic project report. |
| [`Docs/Indian_Military_Analytics_Dashboard_Export.pdf`](Docs/Indian_Military_Analytics_Dashboard_Export.pdf) | Static PDF export of the four dashboard pages. |

## Dataset Overview

The Power BI model contains one preprocessed table named `indian_armed_forces_dataset_preprocessed`. The supplied table screenshot shows **5,000 records**. No separate CSV dataset was included in the provided project archives; the model data is embedded in the PBIX project.

The visible fields include:

- **Personnel / service profile:** `Name`, `Gender`, `Age`, `Branch`, `Rank`, `Service ID`, `Officer or Soldier`, `Marital Status`
- **Posting / origin:** `Posting Area`, `State of Origin`
- **Service history:** `Years of Service`, `Recruitment Year`, `New Recruit in Year`, `Experience in Combat (Years)`, `Foreign Training`
- **Education / recruitment:** `Education Qualification`, `Training Academy`, `Cadet Type`
- **Awards / readiness:** `Award Name`, `Gallantry Award Received`, `Medical Fitness Status`, `Martyr`
- **Missions / operations:** `Disaster Relief Missions`, `Number of Missions Participated`, `Operation Participated`, `Peacekeeping Missions (UN)`
- **Compensation field:** `Annual Salary (INR)`

The provided archive does not contain an independently verifiable source URL or data dictionary for these records. Please do not interpret the data as official or current military records without separate source validation.

## Open the Power BI Project

1. Download [`Indian_Military_Analytics.pbix`](PowerBI/Indian_Military_Analytics.pbix) from the `PowerBI` folder. For a PBIX file, use GitHub's **Download raw file** option; GitHub does not render the Power BI report inside the browser.
2. Open the downloaded file in **Microsoft Power BI Desktop**.
3. Explore the four report pages and use the available filters / slicers.

[Get Microsoft Power BI Desktop](https://www.microsoft.com/power-platform/products/power-bi/desktop)

## Why GitHub Says It Cannot Show the PBIX File

A `.pbix` file is a binary Power BI project, not a text or image document that GitHub can preview as a web page. The supplied PBIX is approximately **5.84 MB**, so the displayed preview limitation does not by itself indicate a failed upload or an oversized GitHub file. Download the raw file and open it with Power BI Desktop.

## Repository Structure

```text
Indian-military-analytics/
├── README.md
├── PowerBI/
│   └── Indian_Military_Analytics.pbix
├── Docs/
│   ├── Indian_Military_Analytics_Project_Report.pdf
│   └── Indian_Military_Analytics_Dashboard_Export.pdf
└── Assets/
    ├── Dashboard-Previews/
    │   ├── 01-Overview-Dashboard.png
    │   ├── 02-Indian-Army-Dashboard.png
    │   ├── 03-Indian-Navy-Dashboard.png
    │   └── 04-Indian-Air-Force-Dashboard.png
    ├── PowerBI-Development/
    │   ├── 01-Data-Table-View.png
    │   ├── 02-Data-Fields-View.png
    │   ├── 03-Model-View.png
    │   └── 04-Column-Properties-View.png
    └── Project-Evidence/
        ├── LinkedIn-Project-Post.png
        └── GitHub-Repository-Before-Organization.png
```

## Project Links

- **GitHub repository:** https://github.com/Priyanshu-code-stack/Indian-military-analytics
- **LinkedIn project post:** https://www.linkedin.com/posts/priyanshu-519a60321_powerbi-dataanalytics-datavisualization-ugcPost-7519747506222764032-XzXX/

## Preview / Documentation Assets

Additional Power BI development screenshots are available in [`Assets/PowerBI-Development`](Assets/PowerBI-Development/). The LinkedIn post screenshot and the supplied pre-organization GitHub screenshot are preserved in [`Assets/Project-Evidence`](Assets/Project-Evidence/).
