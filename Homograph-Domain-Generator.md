# Homograph Domain Generator

Storm Breaker includes a built-in **IDN homograph and lookalike domain generator** — a reconnaissance tool that creates deceptive domain variations for social engineering assessments and phishing awareness testing.

## What Is a Homograph Attack?

An **IDN homograph attack** exploits the visual similarity between characters from different Unicode scripts. For example, the Cyrillic letter **а** (U+0430) looks identical to the Latin letter **a** (U+0061). An attacker can register a domain like `pаypal.com` (with a Cyrillic а) that is visually indistinguishable from `paypal.com` in many browsers and email clients.

Storm Breaker extends this concept beyond IDN homographs to include **9 categories** of domain confusion techniques, all useful during authorized penetration testing.

## 9 Categories of Domain Confusion

| # | Category | Technique | Example (`paypal.com`) |
|---|----------|-----------|----------------------|
| 1 | **Mono-script Cyrillic** | Replace all possible Latin chars with Cyrillic lookalikes | `раурал.com` (all Cyrillic) |
| 2 | **Mono-script Armenian** | Replace with Armenian lookalike characters | `paypal.com` with Armenian `о`, `h` |
| 3 | **Mono-script Greek** | Replace with Greek lookalike characters | `paypal.cοm` (Greek omicron) |
| 4 | **Mixed-script** | Replace one character at a time with a lookalike | `pаypal.com` (one Cyrillic char) |
| 5 | **Latin diacritic** | Add subtle diacritical marks | `pāypal.com`, `paÿpal.com` |
| 6 | **Digit swap** | Replace letters with similar-looking digits | `paypa1.com` (l→1) |
| 7 | **Bigram swap** | Replace character pairs with visual equivalents | `payrnal.com` (m→rn) |
| 8 | **Edit distance** | Typosquatting variations (double, delete, swap, hyphen, prefix/suffix) | `paypall.com`, `paypl.com`, `login-paypal.com` |
| 9 | **TLD swap** | Swap the top-level domain | `paypal.co`, `paypal.net`, `paypal.org` |

## How to Use

1. Navigate to **Phishing → Homograph** in the operator panel
2. Enter the target domain (e.g., `paypal.com`)
3. Click **Generate**
4. Review the ranked list of lookalike domains
5. Click **Check RDAP** to verify which domains are available for registration

## Generated Output

Each suggestion includes:

| Field | Description |
|-------|-------------|
| **Display** | The lookalike domain as it appears visually |
| **Punycode** | The ACE-encoded form (what you give to a registrar) |
| **Category** | Which confusion technique was used |
| **Script** | The Unicode script involved (Cyrillic, Armenian, Greek, ASCII, etc.) |
| **Registrable** | Whether the domain can potentially be registered |
| **Weakness** | Known browser/registrar defenses against this technique |

## RDAP Availability Check

After generating suggestions, the **Check RDAP** button queries the Registration Data Access Protocol to determine which lookalike domains are:

- **Available** — not currently registered (potential risk)
- **Registered** — already taken (may already be used in attacks)
- **Unknown** — RDAP could not determine status

This information is valuable for:
- **Brand protection** — identifying unregistered lookalike domains before attackers claim them
- **Threat intelligence** — finding already-registered lookalike domains that may be malicious
- **Penetration testing** — selecting a registrable domain for authorized phishing assessments

## Browser Defenses

Modern browsers implement various protections against homograph attacks:

| Defense | Coverage |
|---------|----------|
| Chrome shows punycode for Cyrillic-only domains (since v58) | Mono-Cyrillic |
| Browsers warn on mixed-script domains | Mixed-script |
| Some registrars block IDN registration | Mono-Armenian, Mono-Greek |
| No browser protection | Digit swaps, bigrams, typos, TLD swaps, diacritics |

> **Key insight for security assessments:** Categories 5–9 (diacritics, digit swaps, bigrams, typosquatting, TLD swaps) have **no browser-level protection**. These are the most effective vectors for real-world social engineering.

## Use Cases

- **Red team engagements** — register a convincing lookalike domain for phishing simulations
- **Brand monitoring** — audit which lookalike domains are already registered
- **Security awareness training** — demonstrate to employees how deceptive domain names can be
- **Domain portfolio defense** — identify and defensively register key lookalike variations

> ⚠️ **Legal notice:** Only register and use lookalike domains during authorized security assessments with explicit written permission. Registering domains to impersonate brands without authorization is illegal.

---

← [[Home]] · [[Credential Harvesting]] →
