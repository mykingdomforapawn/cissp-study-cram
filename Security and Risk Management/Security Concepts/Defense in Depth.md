Layered controls so that no single failure exposes the asset: if one control fails, another stops or slows the attack. The underlying philosophy is **assume breach**: design each inner layer as if all outer layers have already failed. See [[CIA Triad]] for what each layer protects and [[AAA Framework]] for the identity controls embedded in the layers.

```text
		   [ DATA ]
			  ||
		( Application )
			  ||
		 ( Endpoint )
			  ||
	      ( Network )
			  ||
	     ( Perimeter )
			  ||
	( Physical / Policies )
```

- **Physical and administrative layer** — guards, fences, badges, background checks, acceptable use policy.
- **Network and perimeter layer** — firewalls, VPNs, DMZ (demilitarized zone), IDS (intrusion detection system); filter traffic before it reaches internal resources.
- **Endpoint, application, and data layer** — antivirus, patching, encryption, MFA; protect the asset itself assuming the network is already compromised.

Control *types* (preventive, detective, corrective, ...) and *categories* (administrative, technical, physical) are independent of layers; a sound design mixes all of them across all layers. See [[Security Controls]].

**Vendor diversity** — the same product at several layers is a hidden single point of failure: one vulnerability bypasses both. Mixing vendors across layers prevents a flaw in one product from collapsing the strategy.

## Security Boundaries

A **security boundary** is the line between two areas, subnets, or environments with different security requirements (office vs. server room, internal network vs. partner extranet, unprivileged process vs. kernel). Controls belong at boundaries; a control placed anywhere else protects nothing that was not already protected.

## The Vocabulary of Layering

These terms are the same idea (no single boundary is trusted to hold) applied at different levels:

| Term | Where it applies |
|---|---|
| **Layering** | Multiple controls in series |
| **Zones** | Network areas of differing trust (internal, DMZ, external) |
| **Segmentation** | Dividing a network so traffic cannot move freely between parts |
| **Compartments** | Isolating information so access to one part grants no access to others |
| **Silos** | Separated functional or data areas with no lateral path between them |
| **Realms** | Administrative domains under separate authority |
| **Classifications** | Sensitivity levels that stratify data the way zones stratify networks |
| **Lattice structure** | Formal model of security levels and the permitted flows between them |
| **Protection rings** | Processor and OS privilege levels, from kernel outward |
