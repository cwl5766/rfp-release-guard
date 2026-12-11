# RFP Release Guard

A class prototype for BUAN 6385 (Robotic Process Automation, UT Dallas, Fall 2026). It checks vendors and a purchase requisition before a request for proposal (RFP) is released for a purchase under $25,000, and prepares the RFP form.

**Live app:** https://cwl5766.github.io/rfp-release-guard/

All vendors, scores, part numbers and names are synthetic. No real company data is used. The app is one self contained HTML file. It makes no network requests, needs no login and needs no installation. It runs in a modern web browser.

## What it does

1. **Requisition tab.** Enter part number, quantity, NAICS code, value, terms and need date. The rules check the fields, the $25,000 threshold, a minimum lead time and a rolling 30 day total for the same requester and part (a possible order splitting flag).
2. **Vendors tab.** Seven synthetic vendors. Each is checked for a Diamond score that is not red, a cyber rating at or above the cutoff (0 to 100), an Exostar profile, and data that is recent and not dated in the future (more than five minutes ahead is rejected). At least three eligible vendors are required.
3. **Check and Release tab.** Check runs every rule and explains each failure. Release checks everything again, then fills in the RFP form and records a **simulated** release. Nothing is transmitted to anyone.
4. **Audit log.** Every check, release, blocked release, settings change and reset is recorded.
5. **Settings tab (demonstration controls).** Values can be changed, but only within safe limits: threshold up to $25,000, cyber cutoff 60 to 100, data age 1 to 24 hours, at least 3 vendors. A kill switch blocks every release.
6. **Test suite tab.** 51 named checks run in the browser against the same rule code.
7. **Reset demo.** Restores default settings, vendor data, requisition and release history and turns the kill switch off. The audit log is kept and gets a "Demo reset" entry. (A production system would not allow audit records to be deleted. "Clear log (demo only)" exists so the tests can be repeated.)

## Try it

The About tab has step by step instructions for five test cases:

* TC1 End to end check and simulated release
* TC2 Ineligible vendor filtering and the minimum vendor count
* TC3 Requisition validation, special terms and the threshold
* TC4 Revalidation at release when a vendor becomes ineligible
* TC5 Order splitting (two $9,000 releases succeed, the third is blocked at $27,000)

Press **Reset demo** between cases.

## Limitations

* A prototype with synthetic data. Not a production system and not connected to any vendor, procurement or document system.
* It checks values against programmed rules. It cannot tell whether the underlying facts are true, or whether a valid NAICS code suits the purchase.
* Order splitting detection flags a pattern for a person to review. It is not proof of intent and does not see purchases split between different requesters.
* Settings, release history and the audit log are stored in the browser on one computer. There are no logins, roles or central storage.
* The cyber cutoff, data age limit, lead time and similar numbers are placeholder policy values.
* Tested in Chrome and Chromium only.
