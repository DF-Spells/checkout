# checkout

## Checkout Action (Dev-Fantasy Edition)

![Version](https://img.shields.io/badge/version-v4-blue.svg)

This repository provides a custom-branded version of the official GitHub `actions/checkout`. We created this to maintain our organization's branding while utilizing the power and security of GitHub's official tools.

## 🚀 Why this repo?
At **Dev Void Fantasy**, we believe in consistency and personal branding. This action is a **composite wrapper** around the official `actions/checkout@v4`. 

- **Authentic Performance:** It works exactly like the official action.
- **Branding:** Use our organization name in your workflow files.
- **Security:** It internally calls the official GitHub-maintained action, so you get all the security updates.

---

## 🛠 Usage

You can use this action in your CI/CD pipeline just like the official one. Simply replace `actions/checkout@v4` with `DF-Spells/checkout@v4`.

### Basic Example:
```yaml
steps:
  - name: Checkout Code
    uses: DF-Spells/checkout@v4
```
