---
title: Publications
icon: fas fa-book-open
order: 1
hide_title: true
---

![Publications Banner](/assets/img/banner.jpg)

<style>
  /* Make banner stretch to the panel divider */
  .content > p:first-child a { display: block; }
  .content > p:first-child img {
    width: 100vw;
    max-width: none;
    display: block;
    position: relative;
    left: 50%;
    transform: translateX(-50%);
  }
  @media (min-width: 1200px) {
    .content > p:first-child img {
      /* On xl: stretch from left edge of content to the panel divider */
      width: calc(100% + 5rem);
      left: -1.75rem;
      transform: none;
    }
  }
  .content details ul { margin-top: 0.25rem; }
  #toggle-all {
    border: none;
    background: #fff;
    color: #000;
    padding: 0.45rem 1.1rem;
    border-radius: 0.5rem;
    cursor: pointer;
    font-size: 0.9rem;
    font-weight: 600;
    margin-bottom: 0.75rem;
    letter-spacing: 0.02em;
    transition: opacity 0.2s;
  }
  #toggle-all:hover {
    opacity: 0.85;
  }
</style>

<button id="toggle-all" onclick="(function(){
  var details = document.querySelectorAll('.content details');
  var anyOpen = Array.from(details).some(function(d){ return d.open; });
  details.forEach(function(d){ d.open = !anyOpen; });
  document.getElementById('toggle-all').textContent = anyOpen ? 'Expand All' : 'Collapse All';
})()">Expand All</button>

<details>
<summary style="font-size:1.2rem"><span style="display:inline-block;vertical-align:top;max-width:calc(100% - 2em)">🧯 <strong>Supply Chain Incidents</strong></span></summary>
<ul class="content ps-0">
  <li class="px-md-3">
    <a href="/openapi-react-query-codegen-npm-compromise/">OpenAPI React Query Codegen Compromised in Mini Shai-Hulud npm Supply Chain Attack</a>
  </li>
  <li class="px-md-3">
    <a href="/miasma-mini-shai-hulud-hits-immobiliarelabs-npm-packages/">Miasma Mini Shai-Hulud Hits ImmobiliareLabs npm Packages</a>
  </li>
  <li class="px-md-3">
    <a href="/mini-shai-hulud-campaign-hits-red-hat-cloud-services-npm-packages/">Mini Shai-Hulud Campaign Hits Red Hat Cloud Services npm Packages</a>
  </li>
  <li class="px-md-3">
    <a href="/antv-packages-compromised/">Mini Shai-Hulud Hits @antv Ecosystem, 639 Compromised npm Package Versions</a>
  </li>
  <li class="px-md-3">
    <a href="/checkmarx-supply-chain-compromise/">Malicious Checkmarx Artifacts Found in Official KICS Docker Repository and Code Extensions</a>
  </li>
  <li class="px-md-3">
    <a href="/namastex-npm-packages-compromised-canisterworm/">Namastex.ai npm Packages Hit with TeamPCP-Style CanisterWorm Malware</a>
  </li>
  <li class="px-md-3">
    <a href="/canisterworm-npm-publisher-compromise-deploys-backdoor-across-29-packages/">CanisterWorm: npm Publisher Compromise Deploys Backdoor Across 29+ Packages</a>
  </li>
  <li class="px-md-3">
    <a href="/sandworm-mode-npm-worm-ai-toolchain-poisoning/">SANDWORM_MODE: Shai-Hulud-Style npm Worm Hijacks CI Workflows and Poisons AI Toolchains</a>
  </li>
  <li class="px-md-3">
    <a href="/glassworm-loader-hits-open-vsx-via-suspected-developer-account-compromise/">GlassWorm Loader Hits Open VSX via Developer Account Compromise</a>
  </li>
  <li class="px-md-3">
    <a href="/shai-hulud-strikes-again-v2/">Shai Hulud Strikes Again (v2)</a>
  </li>
  <li class="px-md-3">
    <a href="/tinycolor-supply-chain-attack-affects-40-packages/">Popular Tinycolor npm Package Compromised in Supply Chain Attack Affecting 40+ Packages</a>
  </li>
  <li class="px-md-3">
    <a href="/npm-is-package-hijacked-in-expanding-supply-chain-attack/">npm 'is' Package Hijacked in Expanding Supply Chain Attack</a>
  </li>
  <li class="px-md-3">
    <a href="/massive-npm-malware-campaign-leverages-ethereum-smart-contracts/">Massive npm Malware Campaign Leverages Ethereum Smart Contracts To Evade Detection and Maintain Control</a>
  </li>
</ul>
</details>

<details>
<summary style="font-size:1.2rem"><span style="display:inline-block;vertical-align:top;max-width:calc(100% - 2em)">🇰🇵 <strong>North Korea — Contagious Interview</strong></span></summary>
<ul class="content ps-0">
  <li class="px-md-3">
    <a href="/contagious-interview-campaign-spreads-across-5-ecosystems/">North Korea's Contagious Interview Campaign Spreads Across 5 Ecosystems, Delivering Staged RAT Payloads</a>
  </li>
  <li class="px-md-3">
    <a href="/north-korea-contagious-interview-npm-attacks/">Inside the GitHub Infrastructure Powering North Korea's Contagious Interview npm Attacks</a>
  </li>
  <li class="px-md-3">
    <a href="/north-korea-contagious-interview-campaign-338-malicious-npm-packages/">North Korea's Contagious Interview Campaign Escalates: 338 Malicious npm Packages, 50,000 Downloads</a>
  </li>
  <li class="px-md-3">
    <a href="/contagious-interview-campaign-escalates-67-malicious-npm-packages/">Contagious Interview Campaign Escalates With 67 Malicious npm Packages and New Malware Loader</a>
  </li>
  <li class="px-md-3">
    <a href="/north-korean-contagious-interview-campaign-drops-35-new-malicious-npm-packages/">Another Wave: North Korean Contagious Interview Campaign Drops 35 New Malicious npm Packages</a>
  </li>
  <li class="px-md-3">
    <a href="/lazarus-expands-malicious-npm-campaign-11-new-packages-add-malware-loaders-and-bitbucket/">Lazarus Expands Malicious npm Campaign: 11 New Packages Add Malware Loaders and Bitbucket Payloads</a>
  </li>
  <li class="px-md-3">
    <a href="/lazarus-strikes-npm-again-with-a-new-wave-of-malicious-packages/">Lazarus Strikes npm Again with New Wave of Malicious Packages</a>
  </li>
  <li class="px-md-3">
    <a href="/north-korean-apt-lazarus-targets-developers-with-malicious-npm-package/">North Korean APT Lazarus Targets Developers with Malicious npm Package</a>
  </li>
</ul>
</details>

<details>
<summary style="font-size:1.2rem"><span style="display:inline-block;vertical-align:top;max-width:calc(100% - 2em)">📊 <strong>Threat Landscape &amp; Cross-Ecosystem Research</strong></span></summary>
<ul class="content ps-0">
  <li class="px-md-3">
    <a href="/fraudulent-engineering-candidates-investigation/">Identifying and Preventing Fraudulent Engineering Candidates: An Investigation into 80 Confirmed Cases</a>
  </li>
  <li class="px-md-3">
    <a href="/surveillance-malware-hidden-in-npm-and-pypi-packages/">Surveillance Malware Hidden in npm and PyPI Packages Targets Developers with Keyloggers, Webcam Capture, and Credential Theft</a>
  </li>
  <li class="px-md-3">
    <a href="/2025-blockchain-and-cryptocurrency-threat-report/">2025 Blockchain and Cryptocurrency Threat Report: Malware in the Open Source Supply Chain</a>
  </li>
  <li class="px-md-3">
    <a href="/malicious-open-source-packages-2025-mid-year-threat-report/">The Landscape of Malicious Open Source Packages: 2025 Mid‑Year Threat Report</a>
  </li>
  <li class="px-md-3">
    <a href="/weaponizing-oast-how-malicious-packages-exploit-npm-pypi-and-rubygems/">Weaponizing OAST: How Malicious Packages Exploit npm, PyPI, and RubyGems for Data Exfiltration and Recon</a>
  </li>
</ul>
</details>

<details>
<summary style="font-size:1.2rem"><span style="display:inline-block;vertical-align:top;max-width:calc(100% - 2em)">📦 <strong>npm / JavaScript / TypeScript</strong></span></summary>
<ul class="content ps-0">
  <li class="px-md-3">
    <a href="/spearphishing-campaign-abuses-npm-registry/">Spearphishing Campaign Abuses npm Registry to Target U.S. and Allied Manufacturing and Healthcare Organizations</a>
  </li>
  <li class="px-md-3">
    <a href="/wallet-draining-npm-package-impersonates-nodemailer/">Wallet-Draining npm Package Impersonates Nodemailer to Hijack Crypto Transactions</a>
  </li>
  <li class="px-md-3">
    <a href="/60-malicious-npm-packages-leak-network-and-host-data/">60 Malicious npm Packages Leak Network and Host Data in Active Malware Campaign</a>
  </li>
  <li class="px-md-3">
    <a href="/malicious-koishi-chatbot-plugin/">Malicious Koishi Chatbot Plugin Exfiltrates Messages Triggered by 8-Character Hex Strings</a>
  </li>
  <li class="px-md-3">
    <a href="/malicious-npm-packages-hijack-cursor-editor-on-macos/">Backdooring the IDE: Malicious npm Packages Hijack Cursor Editor on macOS</a>
  </li>
  <li class="px-md-3">
    <a href="/black-basta-dependency-confusion-ambitions-and-ransomware-in-open-source-ecosystems/">Black Basta's Dependency Confusion Ambitions and Ransomware in Open Source Ecosystems</a>
  </li>
  <li class="px-md-3">
    <a href="/gmail-for-exfiltration-malicious-npm-packages-target-solana-private-keys-and-drain-victim-s/">Gmail For Exfiltration: Malicious npm Packages Target Solana Private Keys and Drain Victims' Wallets</a>
  </li>
  <li class="px-md-3">
    <a href="/quasar-rat-disguised-as-an-npm-package/">Quasar RAT Disguised as an npm Package for Detecting Vulnerabilities in Ethereum Smart Contracts</a>
  </li>
  <li class="px-md-3">
    <a href="/skuld-infostealer-returns-to-npm/">Skuld Infostealer Returns to npm with Fake Windows Utilities and Malicious Solara Development Packages</a>
  </li>
  <li class="px-md-3">
    <a href="/malicious-npm-packages-threaten-crypto-developers/">Typosquatting Cryptographic Libraries: Malicious npm Packages Threaten Crypto Developers with Keylogging and Wallet Theft</a>
  </li>
  <li class="px-md-3">
    <a href="/malicious-npm-packages-inject-ssh-backdoors-via-typosquatted-libraries/">Malicious npm Packages Inject SSH Backdoors via Typosquatted Libraries</a>
  </li>
  <li class="px-md-3">
    <a href="/roblox-developers-targeted-with-npm-packages-infected-with-infostealers/">Roblox Developers Targeted with npm Packages Infected with Skuld Infostealer and Blank Grabber</a>
  </li>
  <li class="px-md-3">
    <a href="/author-typosquatting-on-npm/">Author Typosquatting on npm: Attackers Impersonate Sindre Sorhus with Malicious 'chalk-node' Package</a>
  </li>
</ul>
</details>

<details>
<summary style="font-size:1.2rem"><span style="display:inline-block;vertical-align:top;max-width:calc(100% - 2em)">🐍 <strong>PyPI / Python</strong></span></summary>
<ul class="content ps-0">
  <li class="px-md-3">
    <a href="/mini-shai-hulud-miasma-and-hades-worms-target-bioinformatics-and-mcp-developers-via-malicious/">Mini Shai-Hulud, Miasma, and Hades Worms Target Bioinformatics and MCP Developers via Malicious PyPI Wheels</a>
  </li>
  <li class="px-md-3">
    <a href="/pypi-package-impersonates-sympy-to-deliver-cryptomining-malware/">PyPI Package Impersonates SymPy to Deliver Cryptomining Malware</a>
  </li>
  <li class="px-md-3">
    <a href="/monkey-patched-pypi-packages-steal-solana-private-keys/">Monkey-Patched PyPI Packages Use Transitive Dependencies to Steal Solana Private Keys</a>
  </li>
  <li class="px-md-3">
    <a href="/malicious-npm-and-pypi-packages-steal-wallet-credentials/">The Bad Seeds: Malicious npm and PyPI Packages Pose as Developer Tools to Steal Wallet Credentials</a>
  </li>
  <li class="px-md-3">
    <a href="/malicious-pypi-package-exploits-deezer-api-for-coordinated-music-piracy/">Malicious PyPI Package Exploits Deezer API for Coordinated Music Piracy</a>
  </li>
  <li class="px-md-3">
    <a href="/typosquatting-on-pypi-malicious-package-mimics-popular-browser-cookie-library/">Typosquatting on PyPI: Malicious Package Mimics Popular 'browser-cookie3' Library to Steal Sensitive Data</a>
  </li>
</ul>
</details>

<details>
<summary style="font-size:1.2rem"><span style="display:inline-block;vertical-align:top;max-width:calc(100% - 2em)">🐹 <strong>Go Modules / Go</strong></span></summary>
<ul class="content ps-0">
  <li class="px-md-3">
    <a href="/miasma-mini-shai-hulud-hits-leoplatform-npm-packages-go-ecosystem/">Miasma Mini Shai-Hulud Hits LeoPlatform npm Packages and GitHub Actions, Expands to the Go Ecosystem</a>
  </li>
  <li class="px-md-3">
    <a href="/malicious-go-crypto-module-steals-passwords/">Malicious Go "crypto" Module Steals Passwords and Deploys Rekoobe Backdoor</a>
  </li>
  <li class="px-md-3">
    <a href="/malicious-go-packages-impersonate-googles-uuid-library-and-exfiltrate-data/">Malicious Go Packages Impersonate Google's UUID Library and Exfiltrate Data</a>
  </li>
  <li class="px-md-3">
    <a href="/malicious-go-module-disguised-as-ssh-brute-forcer-exfiltrates-credentials/">Malicious Go Module Disguised as SSH Brute Forcer Exfiltrates Credentials via Telegram</a>
  </li>
  <li class="px-md-3">
    <a href="/typosquatted-go-packages-deliver-malware-loader/">Typosquatted Go Packages Deliver Malware Loader Targeting Linux and macOS Systems</a>
  </li>
  <li class="px-md-3">
    <a href="/malicious-package-exploits-go-module-proxy-caching-for-persistence/">Go Supply Chain Attack: Malicious Package Exploits Go Module Proxy Caching for Persistence</a>
  </li>
</ul>
</details>

<details>
<summary style="font-size:1.2rem"><span style="display:inline-block;vertical-align:top;max-width:calc(100% - 2em)">☕ <strong>Maven Central / Java</strong></span></summary>
<ul class="content ps-0">
  <li class="px-md-3">
    <a href="/malicious-maven-package-impersonating-xz-for-java-library/">Malicious Maven Package Impersonating 'XZ for Java' Library Introduces Backdoor Allowing Remote Code Execution</a>
  </li>
</ul>
</details>

<details>
<summary style="font-size:1.2rem"><span style="display:inline-block;vertical-align:top;max-width:calc(100% - 2em)">♦️ <strong>RubyGems / Ruby</strong></span></summary>
<ul class="content ps-0">
  <li class="px-md-3">
    <a href="/malicious-ruby-gems-and-go-modules-steal-secrets-poison-ci/">Malicious Ruby Gems and Go Modules Impersonate Developer Tools to Steal Secrets and Poison CI</a>
  </li>
  <li class="px-md-3">
    <a href="/60-malicious-ruby-gems-used-in-targeted-credential-theft-campaign/">60 Malicious Ruby Gems Used in Targeted Credential Theft Campaign</a>
  </li>
  <li class="px-md-3">
    <a href="/malicious-ruby-gems-exfiltrate-telegram-tokens-and-messages-following-vietnam-ban/">Malicious Ruby Gems Exfiltrate Telegram Tokens and Messages Following Vietnam Ban</a>
  </li>
</ul>
</details>

<details>
<summary style="font-size:1.2rem"><span style="display:inline-block;vertical-align:top;max-width:calc(100% - 2em)">⚙️ <strong>NuGet / .NET</strong></span></summary>
<ul class="content ps-0">
  <li class="px-md-3">
    <a href="/malicious-nuget-package-impersonates-sicoob-sdk/">Malicious NuGet Package Impersonates Sicoob SDK to Exfiltrate Banking Certificates and Passwords</a>
  </li>
  <li class="px-md-3">
    <a href="/malicious-nuget-package-typosquats-popular-net-tracing-library/">Malicious NuGet Package Typosquats Popular .NET Tracing Library to Steal Wallet Passwords</a>
  </li>
  <li class="px-md-3">
    <a href="/malicious-nuget-packages-typosquat-nethereum-to-exfiltrate-wallet-keys/">Malicious NuGet Packages Typosquat Nethereum to Exfiltrate Wallet Keys</a>
  </li>
</ul>
</details>

<details>
<summary style="font-size:1.2rem"><span style="display:inline-block;vertical-align:top;max-width:calc(100% - 2em)">🦀 <strong>Crates / Rust</strong></span></summary>
<ul class="content ps-0">
  <li class="px-md-3">
    <a href="/popular-rust-crates-compromised/">Popular Rust Crates Compromised in Build-Time Supply Chain Attack</a>
  </li>
  <li class="px-md-3">
    <a href="/5-malicious-rust-crates-posed-as-time-utilities-to-exfiltrate-env-files/">5 Malicious Rust Crates Posed as Time Utilities to Exfiltrate .env Files</a>
  </li>
  <li class="px-md-3">
    <a href="/two-malicious-rust-crates-impersonate-popular-logger-to-steal-wallet-keys/">Two Malicious Rust Crates Impersonate Popular Logger to Steal Wallet Keys</a>
  </li>
</ul>
</details>

<details>
<summary style="font-size:1.2rem"><span style="display:inline-block;vertical-align:top;max-width:calc(100% - 2em)">🐘 <strong>Packagist / PHP</strong></span></summary>
<ul class="content ps-0">
  <li class="px-md-3">
    <a href="/famous-chollima-targets-php-developers-through-compromised-packagist-package/">Famous Chollima Targets PHP Developers Through Compromised Packagist Package</a>
  </li>
  <li class="px-md-3">
    <a href="/mini-shai-hulud-packagist-malicious-intercom-php-package-compromise/">Mini Shai-Hulud Spreads to Packagist: Malicious Intercom PHP Package Follows npm Compromise</a>
  </li>
</ul>
</details>

<details>
<summary style="font-size:1.2rem"><span style="display:inline-block;vertical-align:top;max-width:calc(100% - 2em)"><svg viewBox="0 0 16 16" width="1em" height="1em" fill="currentColor" style="vertical-align:-0.15em" aria-hidden="true"><path d="M8 0c4.42 0 8 3.58 8 8a8.013 8.013 0 0 1-5.45 7.59c-.4.08-.55-.17-.55-.38 0-.27.01-1.13.01-2.2 0-.75-.25-1.23-.54-1.48 1.78-.2 3.65-.88 3.65-3.95 0-.88-.31-1.59-.82-2.15.08-.2.36-1.02-.08-2.12 0 0-.67-.22-2.2.82-.64-.18-1.32-.27-2-.27-.68 0-1.36.09-2 .27-1.53-1.03-2.2-.82-2.2-.82-.44 1.1-.16 1.92-.08 2.12-.51.56-.82 1.28-.82 2.15 0 3.06 1.86 3.75 3.64 3.95-.23.2-.44.55-.51 1.07-.46.21-1.61.55-2.33-.66-.15-.24-.6-.83-1.23-.82-.67.01-.27.38.01.53.34.19.73.9.82 1.13.16.45.68 1.31 2.69.94 0 .67.01 1.3.01 1.49 0 .21-.15.45-.55.38A7.995 7.995 0 0 1 0 8c0-4.42 3.58-8 8-8Z"></path></svg> <strong>GitHub Investigations</strong></span></summary>
<ul class="content ps-0">
  <li class="px-md-3">
    <a href="/time-as-a-signal/">Time as a Signal: Hunting Coordinated Abuse in Open Source Ecosystems</a>
  </li>
  <li class="px-md-3">
    <a href="/github-actions-abuse-powers-cpanel-and-whm-exploitation/">Large-Scale GitHub Actions Abuse Powers a Distributed cPanel and WHM Exploitation Campaign</a>
  </li>
  <li class="px-md-3">
    <a href="/malicious-go-module-exposes-github-malware-lure-network/">Malicious Go Module Exposes GitHub Malware Lure Network Spanning 222 Repositories</a>
  </li>
</ul>
</details>

<details>
<summary style="font-size:1.2rem"><span style="display:inline-block;vertical-align:top;max-width:calc(100% - 2em)">🧩 <strong>Extensions / Chrome / Firefox / VS Code / OpenVSX</strong></span></summary>
<ul class="content ps-0">
  <li class="px-md-3">
    <a href="/glassworm-vscode-themes/">Pretty Themes, Hidden Loaders: GlassWorm-Linked Extensions Span VS Code Marketplace and Open VSX</a>
  </li>
  <li class="px-md-3">
    <a href="/chrome-firefox-crypto-data-theft/">Malicious Chrome and Firefox Extensions Steal Crypto Traders’ Session and Wallet Data</a>
  </li>
  <li class="px-md-3">
    <a href="/firefox-crypto-wallet-theft/">77 Firefox Extensions Linked to Crypto Wallet and Credential Theft</a>
  </li>
  <li class="px-md-3">
    <a href="/chrome-and-firefox-extensions-free-vpns-add-clipboard-stealers/">Chrome and Firefox Extensions Posing as Free VPNs Add Clipboard Stealers via Malicious Updates</a>
  </li>
  <li class="px-md-3">
    <a href="/73-open-vsx-sleeper-extensions-glassworm/">73 Open VSX Sleeper Extensions Linked to GlassWorm Show New Malware Activations</a>
  </li>
  <li class="px-md-3">
    <a href="/open-vsx-transitive-glassworm-campaign/">72 Malicious Open VSX Extensions Linked to GlassWorm Campaign Now Using Transitive Dependencies</a>
  </li>
  <li class="px-md-3">
    <a href="/fake-imtoken-chrome-extension-steals-seed-phrases-via-phishing-redirects/">Fake imToken Chrome Extension Steals Seed Phrases via Phishing Redirects</a>
  </li>
  <li class="px-md-3">
    <a href="/malicious-chrome-extension-steals-meta-business-manager-exports-and-totp-2fa-seeds/">Malicious Chrome Extension Steals Meta Business Manager Exports and TOTP 2FA Seeds</a>
  </li>
  <li class="px-md-3">
    <a href="/malicious-chrome-extension-steals-mexc-api-keys/">Malicious Chrome Extension Steals MEXC API Keys for Account Takeover</a>
  </li>
  <li class="px-md-3">
    <a href="/malicious-chrome-extension-exfiltrates-seed-phrases/">Malicious Chrome Extension Exfiltrates Seed Phrases, Enabling Wallet Takeover</a>
  </li>
  <li class="px-md-3">
    <a href="/131-spamware-extensions-targeting-whatsapp-flood-chrome-web-store/">131 Spamware Extensions Targeting WhatsApp Flood Chrome Web Store</a>
  </li>
</ul>
</details>

<details>
<summary style="font-size:1.2rem"><span style="display:inline-block;vertical-align:top;max-width:calc(100% - 2em)">🕵️ <strong>Cybercrime, Underground Economy &amp; Influence Operations Research</strong></span></summary>
<ul class="content ps-0">
  <li class="px-md-3">
    <a href="/exploiting-npm-to-build-a-blockchain-powered-botnet/">Threat Actor Exposes Playbook for Exploiting npm to Build Blockchain-Powered Botnets</a>
  </li>
  <li class="px-md-3">
    <a href="/noxia-emerging-dark-web-bulletproof-hosting-provider/">Noxia: Emerging Dark Web Hosting Provider Targets Python, Node.js, Go, and Rust Ecosystems</a>
  </li>
  <li class="px-md-3">
    <a href="/current-trends-in-the-turkish-language-dark-web/">Current Trends in the Turkish-Language Dark Web</a>
  </li>
  <li class="px-md-3">
    <a href="/combating-human-trafficking-with-threat-intelligence-prosecution/">Combating Human Trafficking With Threat Intelligence — Prosecution</a>
  </li>
  <li class="px-md-3">
    <a href="/the-business-of-fraud-how-cybercrime-gets-monetized/">The Business of Fraud: An Overview of How Cybercrime Gets Monetized</a>
  </li>
  <li class="px-md-3">
    <a href="/checkers-brute-forcers-password-management/">Checkers and Brute Forcers Highlight Dangers of Poor Password Management</a>
  </li>
  <li class="px-md-3">
    <a href="/underground-economy-automation/">Combating the Underground Economy's Automation Revolution</a>
  </li>
  <li class="px-md-3">
    <a href="/disinformation-service-campaigns/">The Price of Influence: Disinformation in the Private Sector</a>
  </li>
</ul>
</details>
