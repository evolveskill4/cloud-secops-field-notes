# Cloud & SecOps Field Notes

This open-source handbook collects practical, vendor-neutral checklists for cloud engineers, junior SOC analysts, and infrastructure learners working across Linux, hybrid networks, and multi-cloud environments.

Every note here focuses on hands-on troubleshooting habits rather than slide-deck theory:

- **[IAM Least-Privilege Audit](iam-least-privilege-checklist.md):** A structured review workflow for trimming wildcard permissions, temporary credentials, and risky trust policies.
- **[Network Egress Debugging](network-egress-troubleshooting.md):** A step-by-step packet and route verification checklist when private cloud workloads fail to reach external APIs or internal endpoints.

## How to Use These Checklists

1. Run through the verification commands inside a sandbox or lab account before modifying production policies.
2. Document baseline outputs (route tables, effective IAM policies, and DNS responses) so you can diff changes cleanly during incident reviews.
3. Pair hands-on lab practice with structured exam blueprints if you are mapping these operational skills to role-based IT credentials.

## Study Roadmap Reference

If you are aligning these cloud and security labs with structured certification tracks across AWS, Microsoft Azure, CompTIA, or Fortinet, you can review organized study paths in the [EvolveSkill Certification Blog & Study Guides Hub](https://evolveskill4.com/blog-hub/).

## License

Maintained as an open community reference under the MIT License.
