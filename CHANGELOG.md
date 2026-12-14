## [v1.0.9] - 2026-12-14
### :wrench: Chores
- [`cce8adc`](https://github.com/terraform-do-modules/terraform-digitalocean-vpc/commit/cce8adcdd7b42a501ddd6929e03a53eb1b48451d) - **deps**: bump clouddrove/github-shared-workflows/.github/workflows/security-checkov.yml *(commit by [@dependabot[bot]](https://github.com/apps/dependabot))*


## [v1.0.8] - 2026-11-16
### :wrench: Chores
- [`d19c5d2`](https://github.com/terraform-do-modules/terraform-digitalocean-vpc/commit/d19c5d2ad98ea6b01fe9b490bab5d58329c3dfa7) - **deps**: bump terraform-do-modules/labels/digitalocean *(commit by [@dependabot[bot]](https://github.com/apps/dependabot))*


## [1.0.4] - 2026-02-25

### 📚 Documentation
- Added `docs/architecture.md` — architecture guidance and operational checklist
- Added `docs/io.md` — full inputs/outputs reference table

### 💡 Examples
- Added `_examples/terragrunt/` — Terragrunt example with DO Spaces remote state and OpenTofu support

### 👷 CI/CD & GitHub
- Added `.github/ISSUE_TEMPLATE/` — bug report, feature request, and config templates
- Added `SECURITY.md` — vulnerability reporting policy
- Standardized all workflow SHA pins and removed `workflows.old/`
- Upgraded `.pre-commit-config.yaml` to gruntwork-io/pre-commit v0.1.23 and pre-commit-hooks v4.5.0

## [1.0.2] - 2026-02-06

### Changes
- 🐛 fix: update tf-checks workflow to match available examples
- ⬆️ upgrade: update examples to use provider >= 2.70.0
- 📚 Add comprehensive CONTRIBUTING.md
- ⬆️ Upgrade provider & standardize workflows
- 📝 Update CHANGELOG for v1.0.1
- chore: update Terraform version requirement to >= 1.5.4
- Merge pull request #42 from terraform-do-modules/fix/workflow
- fix: updated workflow
- fix: updated workflow
- Bump actions/checkout from 4 to 6 (#41)

# Changelog
All notable changes to this project will be documented in this file.


## [1.0.1] - 2026-02-06

### ⬆️ Dependencies
- Updated Terraform version requirement to >= 1.5.4

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.0] - 2023-07-25
### :bug: Bug Fixes
- [`54c2567`](https://github.com/terraform-do-modules/terraform-digitalocean-vpc/commit/54c2567168ba08b7186b63f7eef38c491cc14da6) - update readme.yml *(commit by [@themaheshyadav](https://github.com/themaheshyadav))*
- [`293e076`](https://github.com/terraform-do-modules/terraform-digitalocean-vpc/commit/293e07619183f897bd7caabb144fddcb3ad23c3c) - replace enable_vpc variable to enabled *(commit by [@themaheshyadav](https://github.com/themaheshyadav))*
- [`21f0622`](https://github.com/terraform-do-modules/terraform-digitalocean-vpc/commit/21f0622fd2387e328256a6898a6adc76a8e8513d) - update license name in readme.yaml *(commit by [@themaheshyadav](https://github.com/themaheshyadav))*
- [`08aef5b`](https://github.com/terraform-do-modules/terraform-digitalocean-vpc/commit/08aef5bd376cf07519e0a3e5c010aaa5907887b9) - update source of labels module *(commit by [@themaheshyadav](https://github.com/themaheshyadav))*
- [`1f7bd0e`](https://github.com/terraform-do-modules/terraform-digitalocean-vpc/commit/1f7bd0e80ab57dc487fa6a0dfb48cb1a007b814e) - update default value of managedby variable *(commit by [@themaheshyadav](https://github.com/themaheshyadav))*


[1.0.0]: https://github.com/terraform-do-modules/terraform-digitalocean-vpc/compare/0.0.1...1.0.0
[v1.0.8]: https://github.com/terraform-do-modules/terraform-digitalocean-vpc/compare/v1.0.7...v1.0.8
[v1.0.9]: https://github.com/terraform-do-modules/terraform-digitalocean-vpc/compare/v1.0.8...v1.0.9
