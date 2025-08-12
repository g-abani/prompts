**Objective**: Create a comprehensive classification system for website pages by analyzing their structure, style, and components (excluding headers/footers)

**Task Overview**: 
Crawl through the provided sitemap, analyze each page's design patterns and components, then create a taxonomy of page types based on layout, functionality, and content structure.

**Sitemap Source**: https://websiteaddress/sitemap.xml

**Analysis Requirements**:

**1. Page Content Analysis**:
- Extract and analyze the main content area only (exclude header, footer, navigation bars)
- Identify primary content components: text blocks, images, forms, videos, galleries, etc.
- Document layout patterns: single column, multi-column, grid layouts, card-based designs
- Note interactive elements: buttons, forms, search bars, filters, carousels

**2. Component Identification**:
- **Content Types**: Articles, product listings, contact forms, about pages, landing pages
- **Visual Elements**: Hero sections, image galleries, testimonials, pricing tables
- **Functional Components**: Search functionality, filtering systems, user login areas, shopping carts
- **Media Usage**: Video players, image slideshows, downloadable resources, embedded maps

**3. Page Style Classification**:
- **Layout Structure**: How content is organized and presented
- **Design Patterns**: Card layouts, list views, dashboard styles, magazine formats
- **Content Density**: Text-heavy, image-focused, mixed media, minimal/sparse
- **User Intent**: Informational, transactional, navigational, comparison-focused

**4. Classification Framework**:
Create categories such as:
- **Homepage/Landing Pages**: Entry points with mixed content and CTAs
- **Content Pages**: Blog posts, articles, news, resources
- **Product/Service Pages**: Detailed descriptions, specifications, pricing
- **Listing Pages**: Category pages, search results, directories
- **Functional Pages**: Contact, about, FAQ, support
- **Interactive Pages**: Forms, calculators, configurators, dashboards
- **Media Pages**: Galleries, videos, downloads, portfolios

**5. Data Collection Process**:
For each page analyzed, document:
- URL and page title
- Primary page purpose/goal
- Main components present (list specific elements)
- Layout style and structure
- Content type and format
- User interaction elements
- Unique features or standout components

**Output Requirements**:

**1. Page Type Taxonomy**: 
- Create 8-12 distinct page categories with clear definitions
- Provide 2-3 example URLs for each category
- List typical components/features for each page type

**2. Detailed Analysis Report**:
- Total pages analyzed from sitemap
- Distribution breakdown (X pages of each type)
- Most common components across the site
- Unique or rare page types discovered

**3. Component Inventory**:
- Comprehensive list of all UI components found
- Frequency of usage across different page types
- Notable design patterns or component combinations

**4. Classification Rules**:
- Clear criteria for how pages should be categorized
- Decision tree or flowchart for future page classification
- Edge cases and how to handle ambiguous pages

**Technical Considerations**:
- Handle pages that require authentication gracefully
- Note any pages that couldn't be accessed or analyzed
- Account for mobile vs desktop variations if detectable
- Skip or flag pages with significant loading errors

**Exclusions**:
- Do not analyze header navigation elements
- Ignore footer content and links
- Skip sidebar navigation (focus on main content area)
- Exclude pop-ups, overlays, or modal content

**Methodology Notes**:
- Explain your approach for component identification
- Detail how you determined page boundaries (main content vs ancillary)
- Note any limitations in the analysis process
- Suggest improvements for future classification efforts

**Expected Deliverable**: A structured report with the page taxonomy, detailed findings, and actionable insights for content strategy and user experience optimization.
