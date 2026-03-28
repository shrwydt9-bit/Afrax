<div align="center">

```
  ██████╗ ███████╗██████╗  █████╗ ██╗  ██╗
 ██╔═══██╗██╔════╝██╔══██╗██╔══██╗╚██╗██╔╝
 ██║   ██║█████╗  ██████╔╝███████║ ╚███╔╝
 ██║▄▄ ██║██╔══╝  ██╔══██╗██╔══██║ ██╔██╗
 ╚██████╔╝██║     ██║  ██║██║  ██║██╔╝ ██╗
  ╚══▀▀═╝ ╚═╝     ╚═╝  ╚═╝╚═╝  ╚═╝╚═╝  ╚═╝
```

# AFRAX v5.0 — Advanced Web Security Framework

[![Rust](https://img.shields.io/badge/Built_with-Rust_2024-orange?style=for-the-badge&logo=rust)](https://rustlang.org)
[![ASM](https://img.shields.io/badge/Assembly-RDTSC·CRC32·POPCNT-red?style=for-the-badge)](src/asm.rs)
[![Modules](https://img.shields.io/badge/Modules-15_Attack_Vectors-critical?style=for-the-badge)](src/modules)
[![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)](LICENSE)
[![Repo](https://img.shields.io/badge/GitHub-shrwydt9--bit%2FAfrax-white?style=for-the-badge&logo=github)](https://github.com/shrwydt9-bit/Afrax)

> ⚠️ **FOR AUTHORIZED SECURITY TESTING ONLY.**

</div>

---

## 🧠 Who We Are

**AFRAX** is an open-source security research project. We build tools that professional penetration testers actually want to use — fast, complete, and precise.

We were frustrated with slow Python scanners and incomplete Go tools. So we built AFRAX from scratch in **Rust** with embedded **x86-64 Assembly** for operations where every nanosecond matters.

---

## ⚡ Assembly Engine (`src/asm.rs`)

Three hardware instructions used directly:

| Instruction | Used In | Purpose |
|---|---|---|
| `RDTSC` | sqli · ports | Sub-millisecond timing for Time-Based SQLi detection |
| `CRC32` (SSE4.2) | xss · dirb · sqli | 10M hash/sec response deduplication |
| `POPCNT` | dirb | Byte entropy → filter fake-200 pages |

At runtime, CPUID is checked and active features shown in banner:
```
⚡ ASM: RDTSC · CRC32/SSE4.2 · POPCNT
```

---

## 🎯 15 Modules

### Injection
| Module | Tests | CVSS | CWE |
|---|---|---|---|
| `sqli` | Error/Boolean/Time(RDTSC)/UNION — 70+ payloads | 9.8 | 89 |
| `xss`  | Basic/Attribute/Filter-Bypass — CRC32 dedup | 8.8 | 79 |
| `lfi`  | Path traversal + PHP wrappers | 9.1 | 22 |
| `ssti` | Jinja2/Twig/Freemarker/ERB/SpEL/Razor/Mako/Velocity | 9.8 | 94 |
| `ssrf` | AWS/GCP/Azure metadata · gopher · file · IPv6 bypass | 9.8 | 918 |

### Authentication
| Module | Tests | CVSS | CWE |
|---|---|---|---|
| `cors` | 7 bypass techniques · reflected origin · null | 9.3 | 346 |
| `jwt`  | alg:none · kid injection · jku SSRF · RS256→HS256 | 9.8 | 347 |

### Audit
| Module | Tests | CVSS | CWE |
|---|---|---|---|
| `headers`  | 10 security headers · cookies · grade A-F | — | — |
| `redirect` | 22 payloads × 28 parameters | 6.1 | 601 |
| `graphql`  | Introspection · batching · CSRF via GET · DoS | 5.3 | 200 |

### Recon
| Module | Tests | — | — |
|---|---|---|---|
| `fingerprint` | 17+ WAF/CDN sigs · CMS · Framework · WAF probe | — | — |
| `ssl`         | HSTS · HTTP→HTTPS · TLS ports · crt.sh CT | — | — |
| `subdomain`   | crt.sh + DNS brute (Rayon parallel) | — | — |
| `dirb`        | 120+ paths · POPCNT entropy filter · 80 threads | — | — |
| `ports`       | 42/1000/65535 ports · Rayon · RDTSC latency | 7.5 | — |

### Full
```bash
afrax pentest --url "https://target.com" --html
```
Runs all 15 modules in 5 phases. Outputs JSON + HTML report.

---

## 🚀 Installation

```bash
git clone https://github.com/shrwydt9-bit/Afrax.git
cd Afrax
bash install.sh
```

Manual:
```bash
export RUSTFLAGS="-C target-cpu=native"
cargo build --release
sudo cp target/release/afrax /usr/local/bin/
```

---

## 📋 Usage

```bash
# Single modules
afrax sqli        --url "https://site.com/page?id=1"
afrax xss         --url "https://site.com/search?q=test"
afrax lfi         --url "https://site.com/page?file=home"
afrax ssrf        --url "https://site.com/fetch?url=x"
afrax ssti        --url "https://site.com/greet?name=x"
afrax cors        --url "https://api.site.com"
afrax jwt         --url "https://site.com/api/me"
afrax headers     --url "https://site.com"
afrax redirect    --url "https://site.com/login"
afrax graphql     --url "https://site.com"
afrax fingerprint --url "https://site.com"
afrax ssl         --url "https://site.com"
afrax subdomain   --domain site.com
afrax dirb        --url "https://site.com" --ext php,html
afrax ports       --target site.com --mode full --banners

# Full pentest + HTML report
afrax pentest --url "https://site.com" --params id,user --html

# Custom params
afrax sqli --url "https://site.com/page" --params id,category,search
```

---

## 📊 Performance

| Task | Python tools | **AFRAX v5.0** |
|---|---|---|
| Port scan 65535 | ~120s | **~4s** |
| Dir brute 120 paths | ~45s | **~2s** |
| SQLi full scan | ~60s | **~8s** |
| RAM usage | ~200 MB | **~8 MB** |
| Binary size | needs Python | **3.5 MB** |

---

## 🗂 Structure

```
src/
├── main.rs          CLI — 16 subcommands
├── asm.rs           x86-64 Assembly: RDTSC · CRC32 · POPCNT
├── http.rs          HTTP engine (consistent API for all modules)
├── finding.rs       Universal finding type (CVSS · CWE · fix)
├── ui.rs            Terminal UI (banner · section · vuln · progress)
├── report.rs        JSON + HTML report generator
└── modules/
    ├── sqli.rs      SQL Injection (RDTSC timing)
    ├── xss.rs       XSS (CRC32 dedup)
    ├── lfi.rs       LFI + PHP wrappers
    ├── ssrf.rs      SSRF (cloud metadata + bypass)
    ├── ssti.rs      SSTI (8 engines)
    ├── cors.rs      CORS (7 bypass techniques)
    ├── jwt.rs       JWT (7 attack vectors)
    ├── headers.rs   Security headers
    ├── redirect.rs  Open redirect
    ├── graphql.rs   GraphQL security
    ├── fingerprint  Tech + WAF detection
    ├── ssl.rs       SSL/TLS audit
    ├── subdomain.rs Subdomain enum
    ├── dirb.rs      Dir brute (entropy filter)
    └── ports.rs     Port scanner (Rayon + RDTSC)
```

---

## ⚖️ Legal

✅ Authorized use: systems you own · bug bounty (in scope) · authorized pentest · CTF  
❌ Unauthorized use is illegal under CFAA, Computer Misuse Act, and equivalent laws worldwide.

The authors are **not responsible** for misuse.

---

<div align="center">

**Built with 🦀 Rust · ⚡ Assembly**

[github.com/shrwydt9-bit/Afrax](https://github.com/shrwydt9-bit/Afrax)

</div>
