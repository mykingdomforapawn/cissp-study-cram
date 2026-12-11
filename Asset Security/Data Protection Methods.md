Technical controls that enforce the handling requirements in [[Information and Asset Handling Requirements]], chosen by which [[Identifying and Classifying Assets|data state]] is being protected.

- **Encryption** — the primary control across all three states: at rest for stored data, in transit (TLS, VPN) for data crossing a network, and in use (confidential computing, secure enclaves), which is the hardest and least mature. A simpler in-use control is **purging memory buffers**: clearing the memory that held decrypted sensitive data once the application is done, rather than leaving cleartext until something overwrites it
- **DRM (Digital Rights Management)** — enforces copyright protection and controls what a recipient can do with content after receiving it, extending protection beyond the organization's perimeter. Mechanisms:
	- **DRM license** — a license file tied to the content that defines what the recipient may do (view, print, copy)
	- **Persistent online authentication** — the viewer re-authenticates with a licensing server on each access, so access can be revoked centrally after distribution
	- **Continuous audit trail** — logs every access or use event, traceable to the individual
	- **Automatic expiration** — the content becomes inaccessible after a set date, wherever the copy has ended up
- **CASB (Cloud Access Security Broker)** — sits between users and cloud services to give visibility and policy enforcement over data going to and from cloud apps the organization does not control; often how DLP and access policy are enforced for SaaS
- **Pseudonymization** — replaces identifying fields with an artificial identifier, while the mapping back to the real identity is retained (separately secured); still personal data under the GDPR because re-identification is possible
- **Anonymization** — removes identifying information so the individual can no longer be re-identified, even by the organization itself; properly anonymized data generally falls outside privacy law because it is no longer personal data
- **Tokenization** — replaces sensitive data with a non-sensitive token that has no exploitable value; the original is stored separately in a secure token vault. Common for payment card data (PCI DSS), so systems can process transactions without handling the real card number
- **Masking** — showing only part of a value or substituting realistic fake values, e.g., for non-production copies; see [[Application Security Controls]]
