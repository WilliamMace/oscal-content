# OSCAL Content - Customization Notes

## Purpose

This fork of the official [NIST OSCAL Content](https://github.com/usnistgov/oscal-content) repository is customized for use in federal GRC (Governance, Risk, and Compliance) assessment workflows. It serves as a reference for applying OSCAL machine-readable formats to real-world compliance automation.

## What is OSCAL?

The **Open Security Controls Assessment Language (OSCAL)** is a set of standardized, machine-readable formats developed by NIST for representing security and privacy controls, assessment plans, and assessment results. OSCAL supports:

- **Catalogs** - Security control definitions (e.g., NIST 800-53 Rev 5)
- **Profiles** - Baseline selections (e.g., FedRAMP Low/Moderate/High)
- **System Security Plans (SSPs)** - Documentation of control implementations
- **Assessment Plans and Results** - Structured assessment data
- **POA&Ms** - Plan of Action and Milestones tracking

## Use Cases for GRC Professionals

### 1. Automated Compliance Mapping
Use OSCAL catalog files to programmatically map controls across frameworks (NIST 800-53, CMMC, ISO 27001) instead of manual spreadsheet-based tracking.

### 2. Risk Assessment Support
Reference OSCAL control definitions during the NIST RMF Risk Assessment (RA-3) process to ensure comprehensive control selection and documentation.

### 3. Continuous Monitoring
Leverage machine-readable assessment results to support automated continuous monitoring (CA-7) dashboards and reporting.

### 4. Audit Preparation
Generate structured evidence packages from OSCAL assessment results for internal and external auditors.

## Key Files in This Repository

| Directory | Contents |
|---|---|
| `nist.gov/SP800-53/rev5/` | NIST 800-53 Rev 5 catalog in XML, JSON, and YAML |
| `examples/` | Sample SSPs, profiles, and assessment plans |
| `src/` | Source content used to generate the output formats |

## Relevant Frameworks

- NIST SP 800-53 Rev 5
- NIST SP 800-37 (RMF)
- FedRAMP
- CMMC 2.0
- FISMA

## Resources

- [OSCAL Official Documentation](https://pages.nist.gov/OSCAL/)
- [NIST SP 800-53 Rev 5](https://csrc.nist.gov/publications/detail/sp/800-53/rev-5/final)
- [FedRAMP OSCAL Resources](https://www.fedramp.gov/oscal/)

---

*Maintained by William Mace as part of a GRC portfolio project.*
