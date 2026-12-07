# Changelog

## [v0.35.0]

### Removed
- Removed support for the deprecated `reset` action in the
  `pnap_server` resource because the BMC API no longer supports
  this operation. Remove `action = "reset"` from existing
  Terraform configurations before upgrading.