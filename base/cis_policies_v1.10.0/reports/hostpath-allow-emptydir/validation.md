# Validation Report
_Generated_: 2026-01-05T17:12:14.400047Z

## Static Validation
- **kubeconform** (/tmp/mcp-4qbz2wqm/base/cis_policies_v1.10.0/templates/hostpath-allow-emptydir-template.yaml): PASS
- **kubeconform** (/tmp/mcp-4qbz2wqm/base/cis_policies_v1.10.0/constraints/hostpath-allow-emptydir-constraint.yaml): PASS

## LLM Validation
- Status: PASS
- Score: 95
- Warnings:
    - Parameters allowedVolumes and disallowedVolumes are defined but not used in the Rego policy.
- Suggestions:
    - If you want to enforce the allowedVolumes list, add logic to check that each volume is in input.parameters.allowedVolumes.
    - If you want to enforce the disallowedVolumes list, add logic to check that no volume is in input.parameters.disallowedVolumes.