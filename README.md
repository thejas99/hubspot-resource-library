
# HubSpot Resource Library

A dynamic resource library built using HubSpot CMS, HubDB, HubL, HTML and CSS.

## Live Demo

[View Resource Library](https://248234018.hs-sites-na2.com/resources)

## Features

- HubDB-driven resource listing
- Dynamic resource detail pages
- Resource type and topic filtering
- Shareable URL-based filters
- Pagination with six resources per page
- Resources sorted by publishing date
- Invalid filter handling and empty states
- Related resources based on matching topics
- Maximum three related resources
- Responsive design
- Dynamic SEO titles and meta descriptions
- Canonical URLs
- JSON-LD structured data

## Technologies Used

- HubSpot CMS
- HubDB
- HubL
- HTML5
- CSS3

## Project Structure

    resource-modules/
        resource-listing.module/
            module.html
            module.css
        related-resources.module/
            module.html
            module.css
    resource-templates/
        resource-listing.html
    README.md

## HubDB Configuration

Table ID: 6483982012

| Column | Field Type |
|--------|------------|
| name | Text |
| path | Text |
| type | Select |
| topic | Select |
| summary | Text |
| featured_image | Image |
| publish_date | Date |
| body | Rich Text |

Dynamic pages are enabled using HubDB's built-in Page title and Page path fields.

## Setup Instructions

1. Create a HubDB table with the required columns.
2. Enable dynamic page creation.
3. Populate the resource data, Page titles and Page paths.
4. Create the modules and template in Design Manager.
5. Update the HubDB table ID and module paths as required.
6. Create a website page using the resource listing template.
7. Connect the HubDB table as the dynamic page data source.
8. Publish the table and website page.

## Example URLs

- All resources: `/resources`
- Type filter: `/resources?type=webinar`
- Topic filter: `/resources?topic=ai`
- Combined filters: `/resources?type=webinar&topic=ai`
- Pagination: `/resources?page=2`
- Detail page: `/resources/revops-automation-best-practices`

## Implementation

A single template handles both the resource listing and individual detail pages using `dynamic_page_hubdb_row`.

Filtering, pagination and related resource selection are implemented server-side using HubL without additional JavaScript.
