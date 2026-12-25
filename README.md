<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/banner-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/banner-light.svg">
  <img alt="Adel Öztürk, B.Sc. Computer Engineering student at RWTH Aachen University" src="./assets/banner-light.svg" width="100%">
</picture>

<br>

Computer Engineering undergraduate at RWTH Aachen University. I work on C++ systems code, Python and PowerShell automation, multi-step workflows, and local AI setups.

Portfolio: [adel-ozturk.github.io](https://adel-ozturk.github.io) · LinkedIn: [linkedin.com/in/adel-oeztuerk](https://www.linkedin.com/in/adel-oeztuerk/)

### Technical stack

| Area | Tools |
| :--- | :--- |
| Systems & Core | `C++` (Modern C++20, OOP, RAII, Smart Pointers, STL), `C` |
| Scripting & Automation | `Python`, `PowerShell`, `Pytest`, `Ruff` |
| Web & Scientific Computing | `JavaScript`, `HTML`, `CSS`, `MATLAB`, `LaTeX`, `Mermaid` |
| Infra, APIs & Local AI | `Docker`, `Git`, `GitHub Actions`, `MinGW (g++)`, `GDB`, `Caddy`, `Webhooks`, `Zapier`, `MCP`, `Stripe`, `SMTP`, `Ollama`, `llama.cpp` |

### Projects

| Project | Summary | Stack | Link |
| :--- | :--- | :--- | :--- |
| Local AI Workstation | Local-first multimodal AI stack on Windows 11 (RTX 4070 SUPER 12 GB) with Python VRAM arbitration across Ollama, `llama-server`, and ComfyUI, 8 Docker containers behind Caddy, firewall hardening, and `ruff`/`pytest` CI. | `Python` `Docker` `PowerShell` `Ollama` `MCP` | [Repo](https://github.com/adel-ozturk/local-ai-workstation) |
| Mobile AI Workstation | Local AI coding-agent (Ollama Vulkan + OpenCode) and offline Whisper setup on an Intel Core Ultra 7 258V / Arc 140V laptop, with 24 GB VRAM override notes and measured multi-file coding benchmarks. | `PowerShell` `Ollama` `Vulkan` `Whisper` | [Repo](https://github.com/adel-ozturk/mobile-ai-workstation) |
| Learning-CPP | C and Modern C++20 exercises covering OOP, Rule of Three, RAII, custom `new`/`delete` tracking, smart pointers, and multi-file builds, compiled in CI with `-Wall -Wextra -Wpedantic -Werror`. | `C++20` `C11` `g++` `GitHub Actions` | [Repo](https://github.com/adel-ozturk/Learning-CPP) |

### Further experience (no public code)

- Working-student process automation (since Q1 2026): Windows Forms + PowerShell desktop tool wrapping `NAPS2-CLI` to auto-name and file multi-page PDF scans with preview, validation, and overwrite protection.
- Multi-branch booking, deposit, refund, and no-show invoicing workflow connecting TIMIFY, Stripe, Zapier, Claude MCP, Google Workspace, and SMTP, documented with Mermaid diagrams.
- Python (`python-docx`, regex, CSV, XML/XPath) document generator that parses unstructured Word text and populates personalized forms with a dry-run mode.
- University C++ object-oriented traffic simulation covering class hierarchies, memory management, and smart pointers (`C++`, `STL`, `g++`, `GDB`).