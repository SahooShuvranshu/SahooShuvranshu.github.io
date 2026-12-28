<div align="center">

# Contributing Guide

**Thanks for helping improve [sahooshuvranshu.is-a.dev](https://sahooshuvranshu.is-a.dev/).**  
Bug reports, accessibility fixes, typos, and performance tweaks are always welcome.

</div>

---

## 🛠️ How to Contribute

| Type | Steps |
| :--- | :--- |
| **Bug Reports** | Open an issue with clear reproduction steps, browser/device viewport, and a screenshot if visual. |
| **Suggestions** | Open an issue explaining what you'd like to improve and why it fits the Discord Brutalist theme. |
| **Pull Requests** | Fork the repo, create a feature branch, test locally via `python3 -m http.server 8000`, and submit a focused PR. |

---

## ✅ Local Checks Before Opening a PR

1. **Test locally:** Run `python3 -m http.server 8000` so JSON feeds (`media/projects/projects.json`, `media/education/education.json`, `socials/links.json`) load via `fetch()`.
2. **Validate JSON:** Make sure any edited JSON file parses cleanly with zero trailing commas.
3. **Preserve responsive layout:** Check that pages have zero horizontal overflow on mobile (`375px` and `320px`) as well as desktop.
4. **Match line endings:** This repo enforces LF line endings via `.gitattributes`.
5. **Security issues:** Never open public issues for vulnerabilities — see [SECURITY.md](SECURITY.md).

---

## 📜 Code of Conduct

By participating in this repository, you agree to abide by our [Code of Conduct](CODE_OF_CONDUCT.md).
