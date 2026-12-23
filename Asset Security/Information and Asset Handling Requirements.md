Once an asset is classified (see [[Identifying and Classifying Assets]]), the classification translates into rules for handling it across its lifecycle.

- **Data maintenance** — keeping data accurate, current, and consistent with its classification as it is used and modified
- **DLP (Data Loss Prevention)** — monitors and blocks unauthorized movement of sensitive data; network, endpoint, and cloud forms are covered in [[Egress Monitoring]], and CASB in [[Data Protection Methods]]
- **Labeling** — marking data (headers, footers, metadata, physical media stickers) with its classification so handlers know the rules without a lookup. Media-specific rules are in [[Media Management]]
- **Data collection and collection limitations** — collect only the data needed for the stated purpose, which reduces both handling burden and breach exposure. A core privacy principle, echoed in the GDPR's data minimization requirement (see [[Laws]])
- **Data location** — where data is stored and processed, particularly across borders; see [[Data Localization and Sovereignty]]
- **Storing sensitive data** — storage controls match the classification tier (encryption, access restriction, physical security for media). Backups are included: an off-site copy needs a secured, access-controlled facility, not just an unstaffed warehouse
- **Destruction** — deleted data remains on the media until overwritten (**data remanence**), so the sanitization method must match both the classification and the media type:
	- **Erasing** — deleting the file; the weakest method, since it typically removes only the pointer (e.g., the file table entry)
	- **Clear** — overwrite media for reuse within the organization; protects against ordinary recovery tools
	- **Purge** — more intensive sanitization for media leaving organizational control. **Degaussing** works only on magnetic media (HDDs, tapes), not on SSDs or other flash. Flash needs a **cryptographic erase** or the drive's vendor-specific secure-erase command, because wear leveling leaves cells that overwriting cannot reach
	- **Destroy** — physical destruction (shredding, incineration) when the media itself must not survive; the only option for write-once optical media
	- Sanitization is only as reliable as the people performing it: purging, degaussing, or overwriting done **improperly** leaves recoverable data, so procedures must be documented and the result **verified**. Fully destroyed media (such as incinerated) yields no data.
- **Retention** — how long data must be kept, driven by legal/regulatory requirements or business need; expired data should be destroyed rather than kept indefinitely. A **legal hold** suspends normal retention and destruction when litigation or investigation is anticipated
