# Session Log - White Collar Portal

## 2026-03-09

### Completed
- Fixed bug in Manage Customer where creating a new user in a separate tab could overwrite an existing customer record (localStorage issue replaced with hidden fields)
- Updated invoice template:
  - Dynamic bank details per company (Sort Code & Account No)
  - Added postcode to company and customer address
  - Removed "Authorised and Regulated" footer text
  - Bank details now bold with Account No on separate line
  - Increased overall font size
  - Gas Safe logo hidden for "Staffs Gas Services" (non-Ltd)
  - VAT/Company Number footer for "Staffs Gas Services Ltd"
- Fixed RepeatOrder retired menu logic (break loop, prevent basket save)

### In Progress
- PTD Register link automation
  - IVA search working (insolvencydirect.bis.gov.uk)
  - ROI site (roi.aib.gov.uk) blocks all automated access (cURL, Bright Data, Puppeteer all blocked by AWS WAF)
  - Client approved manual link approach for PTD clients
  - Waiting on Lianne for possible alternative register

### Next
- Implement PTD manual link in production
- Apply any remaining invoice feedback from client
