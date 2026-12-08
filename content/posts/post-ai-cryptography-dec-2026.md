---
title: "Did AI Just Break Internet Encryption? What the Evidence Shows and What to Do Next"
date: 2026-12-04T22:30:00+05:30
draft: false
description: "A fact-based examination of RSA-2048 claims, Anthropic's lattice research, and the growing urgency of post-quantum cryptography."
tags: ["cybersecurity", "post quantum cryptography", "AI Security", "software supply chain security", "cryptography bill of materials"]
categories: ["Cybersecurity"]
ShowToc: true
TocOpen: false
---

*Facts checked against public sources as of 3 December 2026. Superscript numbers, such as <sup><a href="#ref-5">[5]</a></sup>, point to the References section at the end. Hover over underlined terms for plain-English definitions.*

## 1. The Rumour

In the final days of November, social media, X (formerly Twitter) in particular, filled with alarm about the supposed end of internet security. The claim was that a <span class="glossary-term" tabindex="0" data-tooltip="A cutting-edge, general-purpose AI system at the leading edge of current capability.">frontier AI model</span> had broken <span class="glossary-term" tabindex="0" data-tooltip="A public-key system whose security rests on the difficulty of factoring huge numbers. The number is the key size in bits: 2,048-bit keys are in common use.">RSA-2048</span>, a widely used form of <span class="glossary-term" tabindex="0" data-tooltip="Encryption where a public key encrypts data and a separate private key decrypts it.">public-key encryption</span> that helps protect online banking, email and websites. Elon Musk amplified the rumour, saying he had heard it from several people, and Germany’s Federal Office for Information Security (<span class="glossary-term" tabindex="0" data-tooltip="Bundesamt für Sicherheit in der Informationstechnik">BSI</span>) confirmed to Reuters on 30 November that its cryptography experts were reviewing the claims<sup><a href="#ref-5">[5]</a><a href="#ref-6">[6]</a></sup>.

## 2. Why the Rumour Gained Traction

The claim had some basis in real events:

* **July.** Anthropic reported that its Claude Mythos Preview model had found an attack that significantly weakens HAWK, an experimental post-quantum signature scheme (a way of creating digital signatures designed to resist quantum computers). Against HAWK-256, a deliberately weakened test version, the attack cut the cost of recovering a <span class="glossary-term" tabindex="0" data-tooltip="The secret value that locks and unlocks encrypted data. Longer keys are generally harder to break.">key</span> from roughly 2<sup>64</sup> steps to 2<sup>38</sup>. Anthropic said deployed systems were unaffected<sup><a href="#ref-7">[7]</a><a href="#ref-8">[8]</a></sup>.
* **September.** Anthropic engineer Stephen Weis factored <span class="glossary-term" tabindex="0" data-tooltip="896-bit keys are now factored and no longer considered secure.">RSA-896</span>, an 896-bit challenge number, with Claude’s help. Claude ported existing open-source factoring software to <span class="glossary-term" tabindex="0" data-tooltip="Graphics processing unit: a chip good at running many calculations in parallel, widely used for AI and heavy computation.">graphics processors (GPUs)</span> and coordinated the run, which took about 10 days and roughly 30 GPU-years of spare capacity. It was a public record, but Weis said it does not affect the security of RSA-2048 keys<sup><a href="#ref-7">[7]</a><a href="#ref-9">[9]</a><a href="#ref-10">[10]</a></sup>. RSA-896 is a far shorter, weaker key than anything used for serious security today.
* **November.** Reports emerged that Anthropic had shared new results with outside cryptographers. Combined with the two results above, this led many people to jump to the most alarming conclusion<sup><a href="#ref-9">[9]</a></sup>.

## 3. So, Did Encryption Break?

No. There is no public demonstration of a break of RSA-2048. The largest RSA number factored in public is still 896 bits, less than half the size of the 2,048-bit keys in common use, and the work involved grows steeply with key size<sup><a href="#ref-9">[9]</a><a href="#ref-10">[10]</a></sup>. None of the four papers Anthropic published on 30 November concerns RSA<sup><a href="#ref-13">[13]</a></sup>.

## 4. The Real Issue Is Timing

For years, upgrading encryption was treated as a long-term research project, something to address later. The events of the past week suggest that we can no longer assume a decade of grace. Moving to newer encryption has become an urgent <span class="glossary-term" tabindex="0" data-tooltip="All the third-party code, libraries, vendors and services your software depends on.">software supply-chain</span> problem: every library, tool, vendor and piece of hardware that our software relies on must be upgraded too, and that takes time.

## 5. Two Separate Stories

Much of the confusion stems from conflating two developments that happened in the same week.

| Date | What happened |
| :--- | :--- |
| **30 Nov** | BSI says it is reviewing the RSA-2048 claims<sup><a href="#ref-5">[5]</a><a href="#ref-6">[6]</a></sup>. Anthropic publishes four lattice papers; an independent review group publishes an initial assessment<sup><a href="#ref-11">[11]</a><a href="#ref-15">[15]</a></sup>. |
| **1 Dec** | UK National Cyber Security Centre (NCSC) Chief Technology Officer Ollie Whitehouse says the NCSC’s advice remains unchanged<sup><a href="#ref-16">[16]</a></sup>. |
| **2 Dec** | US agencies issue a joint statement and the <span class="glossary-term" tabindex="0" data-tooltip="The US National Security Agency.">NSA</span> issues a separate advisory; eight technology companies back them; NCSC CEO Richard Horne delivers a more urgent warning; Cloudflare CEO Matthew Prince comments on the developments via X.<sup><a href="#ref-1">[1]</a><a href="#ref-2">[2]</a><a href="#ref-4">[4]</a><a href="#ref-17">[17]</a><a href="#ref-19">[19]</a></sup>. |
| **3 Dec** | Prince reinforces the seriousness of the situation, declaring that this is “no longer a drill.”<sup><a href="#ref-19">[19]</a><a href="#ref-20">[20]</a></sup>. |

### Track A: The Public Research

The first track played out in public. On 30 November, Anthropic published four papers on <span class="glossary-term" tabindex="0" data-tooltip="Encryption based on hard maths problems about points in a grid (lattice) in many dimensions.">lattice cryptography</span>, the mathematics behind the new post-quantum standards <span class="glossary-term" tabindex="0" data-tooltip="A NIST post-quantum key-exchange standard (used to agree secret keys securely), based on structured lattices.">ML-KEM</span> and <span class="glossary-term" tabindex="0" data-tooltip="A NIST post-quantum digital-signature standard based on structured lattices.">ML-DSA</span>. The headline paper describes a <span class="glossary-term" tabindex="0" data-tooltip="A method that only works on a quantum computer, a machine using quantum physics to solve certain problems much faster.">quantum algorithm</span> for certain <span class="glossary-term" tabindex="0" data-tooltip="Structured lattices have extra mathematical regularity that makes them efficient but gives attackers more to exploit.">structured lattice</span> problems that is <span class="glossary-term" tabindex="0" data-tooltip="Describes how a method’s cost behaves as the problem grows without limit. An asymptotic speed-up may not help at the sizes used in real systems.">asymptotically</span> faster than known methods<sup><a href="#ref-11">[11]</a><a href="#ref-12">[12]</a><a href="#ref-13">[13]</a></sup>. Anthropic said the results were found by an internal Claude model and published machine-checked proofs written in <span class="glossary-term" tabindex="0" data-tooltip="A proof-checking tool that lets computers verify that a mathematical proof is logically correct.">Lean 4</span><sup><a href="#ref-25">[25]</a></sup>.

A panel of 21 independent cryptographers, the <span class="glossary-term" tabindex="0" data-tooltip="The independent panel of 21 cryptographers that reviewed Anthropic’s lattice papers and published an initial assessment.">Cryptography Incident Review Group (CIRG)</span>, had seen drafts from 16 November and published an initial assessment alongside the papers<sup><a href="#ref-15">[15]</a></sup>. Their conclusion: the mathematics is significant, but the attack is “<span class="glossary-term" tabindex="0" data-tooltip="A method that is faster on paper only for astronomically large inputs, and slower than ordinary methods at any size used in practice.">galactic</span>”. It would need vastly more than 2<sup>1000</sup> quantum operations even against the smallest ML-KEM and ML-DSA <span class="glossary-term" tabindex="0" data-tooltip="The size settings of a lattice scheme. ML-KEM and ML-DSA fix the ring degree at 256 and raise security by increasing the module rank.">parameter sets</span>, and it requires a large quantum computer that does not yet exist. No key in use is at risk<sup><a href="#ref-11">[11]</a><a href="#ref-12">[12]</a><a href="#ref-14">[14]</a></sup>. On 1 December, the NCSC added that its guidance to organisations remained unchanged<sup><a href="#ref-16">[16]</a><a href="#ref-17">[17]</a></sup>.

### Track B: The Closed-Door Warnings

The second track surfaced about 24 hours later and rests on private briefings whose contents remain undisclosed.

On 2 December, the White House’s Office of the National Cyber Director (ONCD)</span>, the NSA and the Cybersecurity and Infrastructure Security Agency (CISA)</span> issued a joint statement saying that American AI companies had disclosed discoveries that affect the security of some cryptography currently in use. The agencies’ current assessment was that these discoveries “do not present an immediate and widespread threat”, but they called on industry and government to upgrade digital infrastructure quickly. The statement names no company and no algorithm<sup><a href="#ref-1">[1]</a><a href="#ref-2">[2]</a><a href="#ref-3">[3]</a></sup>.

Separately, the NSA told owners, operators and vendors of <span class="glossary-term" tabindex="0" data-tooltip="US government systems that handle classified information or are critical to military and intelligence functions.">National Security Systems</span> to “immediately accelerate” their move to <span class="glossary-term" tabindex="0" data-tooltip="Encryption designed to resist attacks from future large quantum computers.">post-quantum cryptography</span>, describing AI and quantum computing together as a significant threat to cryptographic systems<sup><a href="#ref-2">[2]</a><a href="#ref-3">[3]</a></sup>. Eight technology companies (Amazon, Anthropic, Apple, Cloudflare, Google, Microsoft, OpenAI and Oracle) then released a short joint statement supporting the guidance<sup><a href="#ref-4">[4]</a><a href="#ref-26">[26]</a></sup>. Cloudflare’s CEO, Matthew Prince, wrote on X: “Do not ignore this. Do not underestimate it. Yes, we were briefed on something. Yes, it’s a big deal. No, we can’t give you all the details yet”<sup><a href="#ref-19">[19]</a><a href="#ref-20">[20]</a></sup>.

### The UK Signal

The clearest sign of a change in tone came from the UK. A day after its CTO said the NCSC’s advice was unchanged, the NCSC’s CEO, Richard Horne, backed the US position and urged organisations with high-value data or critical systems to complete their highest-priority post-quantum actions by 1 January 2031<sup><a href="#ref-4">[4]</a><a href="#ref-17">[17]</a><a href="#ref-21">[21]</a></sup>. That date is not new: it comes from the NCSC’s three-phase roadmap of March 2025, which sets 2028 for discovery and planning, 2031 for the highest-priority migration and 2035 for everything else<sup><a href="#ref-16">[16]</a><a href="#ref-17">[17]</a><a href="#ref-18">[18]</a></sup>. What changed was the urgency of the message, not the deadline.

### What This Suggests

The public record establishes three things. Anthropic’s published papers describe a theoretical attack with no practical impact today. The US agencies say the AI discoveries they were told about are not an immediate, widespread threat. Yet the same agencies and several large technology companies are urging faster migration. What it does not establish is the link between them. The agencies name neither company nor algorithm, so it is not publicly known whether the 2 December warnings concern the published lattice papers, further undisclosed results, or both. Until more is disclosed, that question should be treated as open.

## 6. Why the New Standards Remain Safe Today

Anthropic’s papers target structured lattices, the grid-like mathematical problems that underpin ML-KEM and ML-DSA. Two points explain why those standards are unaffected for now:

* **The attack still requires a quantum computer.** It cannot run on today’s laptops, cloud servers or AI GPU clusters. It would need a large, error-corrected quantum computer, which does not yet exist<sup><a href="#ref-11">[11]</a><a href="#ref-14">[14]</a></sup>.
* **The mathematics does not scale down to real-world parameters.** The speed-up grows as the lattice’s <span class="glossary-term" tabindex="0" data-tooltip="The size settings of a lattice scheme. ML-KEM and ML-DSA fix the ring degree at 256 and raise security by increasing the module rank.">ring degree</span> (*n*) becomes very large. ML-KEM and ML-DSA fix the ring degree at a modest *n* = 256 and add security by increasing the <span class="glossary-term" tabindex="0" data-tooltip="The size settings of a lattice scheme. ML-KEM and ML-DSA fix the ring degree at 256 and raise security by increasing the module rank.">module rank</span> instead. At these sizes, the new attack needs vastly more computation than the best previously known attacks<sup><a href="#ref-12">[12]</a><a href="#ref-14">[14]</a></sup>.

### The Experts’ Caveat

The CIRG advised organisations to keep migrating to ML-KEM and ML-DSA, to build in <span class="glossary-term" tabindex="0" data-tooltip="Designing systems so one cryptographic algorithm can be swapped for another easily, without rewriting the whole application.">crypto-agility</span> and hybrid schemes, and to choose the highest security level each application can support (for example, ML-KEM-1024 rather than ML-KEM-512). The group also expects the attack to be improved over time<sup><a href="#ref-11">[11]</a><a href="#ref-12">[12]</a><a href="#ref-14">[14]</a></sup>. Anthropic said the results slightly lower its confidence in structured lattices while raising it in <span class="glossary-term" tabindex="0" data-tooltip="Unstructured lattices are slower with fewer avenues of attack.">unstructured ones</span><sup><a href="#ref-15">[15]</a></sup>.

Relying on a single family of mathematics is never ideal. Alternatives that rest on different foundations include unstructured lattices (such as <span class="glossary-term" tabindex="0" data-tooltip="A key-exchange scheme based on unstructured lattices, slower than ML-KEM but built on a more conservative mathematical foundation.">FrodoKEM</span>) and hash-based signatures (such as <span class="glossary-term" tabindex="0" data-tooltip="A NIST post-quantum signature standard based on hash functions, a different mathematical foundation from lattices.">SLH-DSA</span>).

## 7. Why the Timeline Collapsed

A close reading of the 2 December statements shows a notable choice of words. Rather than focusing solely on quantum physics, the US agencies refer to advanced AI as <span class="glossary-term" tabindex="0" data-tooltip="The term used in the 2 December US statements for advanced frontier AI models.">“Super Intelligence” (SI)</span> and say that the latest frontier models from American companies have solved some of the most complex mathematical problems that had previously gone unsolved<sup><a href="#ref-3">[3]</a><a href="#ref-26">[26]</a></sup>. Hours later, Cloudflare’s CEO wrote on X that it was urgent to move to post-quantum “(maybe more appropriately called post-AI) standards”<sup><a href="#ref-20">[20]</a><a href="#ref-26">[26]</a></sup>.

For the past decade, upgrading encryption was framed as a race against quantum hardware. While a large, error-corrected quantum computer was widely assumed to be a decade or more away, many organisations felt able to defer the work.

### How AI Changes the Equation

AI alters that calculation. There is no need for a specialised quantum machine if an AI model can uncover mathematical shortcuts in the encryption we use today, and can do so faster than organisations can replace their software.

This makes <span class="glossary-term" tabindex="0" data-tooltip="Attackers store encrypted data today, intending to decrypt it later when stronger tools (quantum or AI-assisted) exist.">“Harvest Now, Decrypt Later”</span> an immediate concern. Attackers can collect encrypted medical records, financial data or trade secrets today and wait until better tools make decryption cheap. The NSA says adversaries are already collecting encrypted traffic with this aim<sup><a href="#ref-17">[17]</a></sup>.

## 8. What to Do Now: A Four-Step Roadmap

When an industry goes on high alert, it is tempting to think everything must be torn down and rebuilt. But migrating to new encryption is a large undertaking that cannot be done overnight. What you can do, starting today, is give your team a focused and practical roadmap.

### Step 1: Map Your Dependencies

Most organisations do not run only their own code. They inherit years of older encryption from <span class="glossary-term" tabindex="0" data-tooltip="Software as a service: software you use online rather than install, such as email or CRM platforms.">SaaS</span> vendors, payment APIs, open-source libraries and cloud infrastructure. If a third-party service relies on outdated encryption, your data is still exposed.

Ask vendors for a <span class="glossary-term" tabindex="0" data-tooltip="A list of all the cryptography (algorithms, keys, libraries) inside a piece of software, like an ingredients label.">Cryptographic Bill of Materials (CBOM)</span>. Just as a food label lists ingredients, a CBOM (for example, in the <span class="glossary-term" tabindex="0" data-tooltip="An open standard for describing software contents, including a format for CBOMs.">CycloneDX</span> standard) lists the cryptography inside a vendor’s software<sup><a href="#ref-24">[24]</a></sup>. When reviewing contracts or renewals, ask for both the CBOM and the vendor’s post-quantum migration plan. US federal policy is moving the same way: Executive Order 14412 directs CISA and NIST to publish minimum CBOM elements by 19 March 2027<sup><a href="#ref-22">[22]</a></sup>.

Audit your hardware. Modern encryption can be demanding. Older <span class="glossary-term" tabindex="0" data-tooltip="A dedicated tamper-resistant device that stores cryptographic keys and performs encryption operations.">Hardware Security Modules (HSMs)</span>, web application firewalls and legacy servers may lack the processing power or memory to run post-quantum algorithms. Identify these bottlenecks before you buy replacements.

> **Spotlight: Third-Party Risk**
> Your own code may be perfectly secure, but you inherit encryption debt from every SaaS platform, partner API and software library you connect to. Treat encryption as a vendor supply-chain issue.

### Step 2: Go Hybrid, Not Just Bigger

A common recommendation has been to move from RSA-2048 to RSA-3072. A larger key is ordinary good hygiene, but it does not defend against quantum computers, and NIST’s final transition report <span class="glossary-term" tabindex="0" data-tooltip="In NIST usage, deprecated means discouraged and to be phased out; disallowed means no longer permitted under NIST standards and guidelines.">deprecates</span> RSA-3072 after 2030 along with RSA-2048<sup><a href="#ref-22">[22]</a></sup>.

The better approach is <span class="glossary-term" tabindex="0" data-tooltip="Combining a classical algorithm with a post-quantum one, so the connection stays secure if either one fails.">hybrid encryption</span>. Rather than replacing your existing encryption overnight and risking bugs, use two layers of protection, like a padlock and a deadbolt on the same door.

* **How it works.** Configure connections to combine a classical algorithm with a post-quantum one, such as <span class="glossary-term" tabindex="0" data-tooltip="A widely used classical key-exchange algorithm, often paired with ML-KEM in hybrid setups.">X25519</span> with ML-KEM-768, in protocols like <span class="glossary-term" tabindex="0" data-tooltip="The current version of the protocol that secures web traffic (the padlock in your browser).">TLS 1.3</span> or <span class="glossary-term" tabindex="0" data-tooltip="Secure Shell: a protocol for securely logging in to and managing remote computers.">SSH</span>. If the newer mathematics turns out to have flaws, the proven classical protection remains as a fallback. The CIRG also advises choosing the highest security level an application can support, so check whether ML-KEM-1024 is feasible for your most sensitive systems<sup><a href="#ref-14">[14]</a></sup>.
* **Test under load.** Confirm that hybrid connections are actually active in production rather than trusting a configuration file. Hybrid keys are larger, so run performance tests to check for strain or added latency.

### Step 3: Build Crypto-Agility

Your engineers should not have to scramble every time researchers find a new mathematical shortcut. Crypto-agility means designing systems so that one cryptographic algorithm can be swapped for another without rewriting the entire codebase. The NCSC has since said that crypto-agility should be part of every post-quantum migration plan<sup><a href="#ref-16">[16]</a></sup>.

Separate business logic from the mathematics. Treat cryptography as an interchangeable component, such as a module or third-party library, rather than hardcoding algorithms into your application. Replacing an algorithm should then be a configuration change, not a software rewrite. Swaps must be like for like: for example, ML-KEM could be replaced by FrodoKEM for key exchange, and ML-DSA by SLH-DSA for signatures.

### Step 4: Define Your Escalation Triggers

The most valuable thing you can do for your team’s focus is to distinguish a viral rumour from a genuine operational emergency. If every social media post pulls engineers away from their priorities, the real migration will never be finished.

Write down objective criteria in advance for when routine migration work becomes a security incident:

| Business-as-usual migration | Emergency incident call |
| :--- | :--- |
| A new theoretical (“asymptotic”) mathematics paper is published | Verified prime factors of an RSA-2048 key are made public |
| “AI breakthrough” claims on X without peer review | A practical attack is demonstrated at the parameter sizes used by deployed ML-KEM or ML-DSA |
| Standard federal or regulatory compliance dates | NIST, the NSA or CISA issues an urgent, <span class="glossary-term" tabindex="0" data-tooltip="Outside the normal, scheduled process, such as an urgent emergency notice.">out-of-band</span> deprecation notice or warning |
| Ongoing post-quantum trials and vendor audits | Credible evidence that attackers are exploiting a break against live systems |

Defining these boundaries now keeps your team grounded, gives them room to do methodical work, and ensures they are ready to act when a threat becomes real.

## 9. Conclusion: From “Someday” to “Right Now”

We are moving from a world of “someday” to a world of “right now”. Over the next few years, compliance milestones will stop being items on a checklist and become urgent operational realities:

* **<span class="glossary-term" tabindex="0" data-tooltip="The NSA’s Commercial National Security Algorithm Suite 2.0: the algorithms and deadlines US national security systems must follow for quantum-resistant cryptography.">NSA CNSA 2.0</span>:** new National Security System acquisitions are expected to be compliant from 1 January 2027, with exclusive use of the new algorithms phased in by category through the early 2030s<sup><a href="#ref-23">[23]</a></sup>.
* **NIST IR 8547 (final, 27 October 2026):** quantum-vulnerable public-key algorithms are deprecated after 2030 and disallowed after 2035<sup><a href="#ref-22">[22]</a></sup>.
* **UK NCSC:** discovery and planning by 2028, highest-priority systems by 1 January 2031, and everything by 2035<sup><a href="#ref-16">[16]</a><a href="#ref-17">[17]</a><a href="#ref-18">[18]</a></sup>.

The events of the past few days did not break our cyber defences, but they exposed the real problem. Waiting for a perfect, fully built quantum computer was always a luxury we could not count on. Between steady progress in quantum research and the unpredictable acceleration of AI-driven mathematics, the margin for delay has narrowed sharply.

Updating your encryption is no longer a distant physics problem. It is a software supply-chain, vendor-governance and day-to-day engineering discipline. The organisations that thrive in this “post-AI” era will not be those that panicked, but those that began the methodical, visible work of migrating their systems today.

---

## References

<ol class="references-list">
  <li id="ref-1">Inside Cybersecurity, <a href="https://insidecybersecurity.com/daily-news/cisa-oncd-join-forces-nsa-joint-statement-addressing-cryptography-advancements" target="_blank" rel="noopener">“CISA, ONCD join forces with NSA in joint statement addressing cryptography advancements”</a>, 2 December 2026.</li>
  <li id="ref-2">Technology.org, <a href="https://www.technology.org/2026/12/03/nsa-ai-discoveries-encryption-threat-post-quantum-cisa-joint-statement/" target="_blank" rel="noopener">“NSA urges faster post-quantum shift after AI finds”</a>, 3 December 2026.</li>
  <li id="ref-3">Breachnews, <a href="https://breachnews.com/research/nsa-cisa-oncd-ai-cryptography-discoveries-post-quantum/" target="_blank" rel="noopener">“NSA urges immediate post-quantum encryption shift as US agencies cite AI cryptography discoveries”</a>, 3 December 2026.</li>
  <li id="ref-4">Computer Weekly, <a href="https://www.computerweekly.com/news/366655714/Tech-companies-warn-of-threat-to-encryption-from-AI-and-quantum-computing" target="_blank" rel="noopener">“Tech companies warn of threat to encryption from AI and quantum computing”</a>.</li>
  <li id="ref-5">Security Affairs, <a href="https://securityaffairs.com/204348/hacking/bsi-reviews-unproven-rsa-2048-cracking-claim.html" target="_blank" rel="noopener">“Germany’s BSI reviews unproven RSA-2048 cracking claim”</a>, 30 November 2026.</li>
  <li id="ref-6">Reuters via Devdiscourse, <a href="https://www.devdiscourse.com/article/international/4014148-german-cybersecurity-agency-examines-claim-rsa-2048-encryption-was-cracked" target="_blank" rel="noopener">“German cybersecurity agency examines claim RSA-2048 encryption was cracked”</a>, 30 November 2026.</li>
  <li id="ref-7">FourWeekMBA, <a href="https://fourweekmba.com/ai-anthropics-published-crypto-results-hawk-rsa-896-and-more/" target="_blank" rel="noopener">“Anthropic’s published crypto results: HAWK, RSA-896 and more”</a>.</li>
  <li id="ref-8">DEV Community, <a href="https://dev.to/indirectb/an-ai-model-just-killed-a-post-quantum-cipher-and-factored-two-rsa-records-in-16-days-2ifm" target="_blank" rel="noopener">“An AI model just killed a post-quantum cipher and factored two RSA records in 16 days”</a>.</li>
  <li id="ref-9">Aviatrix, <a href="https://aviatrix.ai/blog/rsa-2048-rumors/" target="_blank" rel="noopener">“What the rumors about RSA-2048 reveal”</a>.</li>
  <li id="ref-10">CyberHunter, <a href="https://cyberhunter.fr/news/anthropic-rsa-2048-rumor" target="_blank" rel="noopener">“Did Anthropic break RSA? Rumor vs verified facts”</a>.</li>
  <li id="ref-11">CASRAI, <a href="https://casrai.org/news/anthropic-post-quantum-lattice-cryptography-research-nist-standards-2026" target="_blank" rel="noopener">“Anthropic publishes AI-derived lattice cryptography papers as experts confirm NIST standards remain safe”</a>.</li>
  <li id="ref-12">Cyber Kendra, <a href="https://www.cyberkendra.com/2026/12/anthropic-lattice-papers-quantum-attack-ml-kem.html" target="_blank" rel="noopener">“Anthropic lattice papers: quantum attack on ML-KEM math”</a>.</li>
  <li id="ref-13">The Next Web, <a href="https://thenextweb.com/news/anthropic-claude-theoretical-attack-post-quantum-encryption" target="_blank" rel="noopener">“Anthropic says Claude found theoretical attack on post-quantum encryption”</a>.</li>
  <li id="ref-14">CiVL, <a href="https://civl.com/news/story/anthropic-s-ai-discovers-quantum-algorithm-for-lattice-cryptography-16a66cfb" target="_blank" rel="noopener">“Anthropic’s AI discovers quantum algorithm for lattice cryptography”</a> (quoting the CIRG initial assessment).</li>
  <li id="ref-15">i10X News, <a href="https://i10x.ai/news/anthropic-claude-lattice-cryptography-ml-kem-ml-dsa-what-it-means" target="_blank" rel="noopener">“Anthropic lattice attack: what it means for ML-KEM”</a>.</li>
  <li id="ref-16">i10X News, <a href="https://i10x.ai/news/analysis-post-quantum-migration-ai-cryptanalysis-nsa-ncsc-bsi" target="_blank" rel="noopener">“Analysis: post-quantum migration speeds up as agencies react to AI cryptanalysis”</a>.</li>
  <li id="ref-17">DEV Community, <a href="https://dev.to/hackerme/the-nsa-wants-a-faster-move-to-post-quantum-encryption-what-website-owners-should-actually-check-43jg" target="_blank" rel="noopener">“The NSA wants a faster move to post-quantum encryption: what website owners should check”</a>.</li>
  <li id="ref-18">NCSC Annual Review 2025, <a href="https://www.ncsc.gov.uk/collection/ncsc-annual-review-2025/timeline" target="_blank" rel="noopener">timeline (three-phase post-quantum migration guidance, March 2025)</a>.</li>
  <li id="ref-19">TheJournal.ie, <a href="https://www.thejournal.ie/ai-companies-strongly-support-calls-for-rapid-upgrades-to-encryption-systems-7246342-Dec2026/" target="_blank" rel="noopener">“‘Do not ignore this’: AI companies support calls for rapid upgrades to encryption systems”</a>, December 2026.</li>
  <li id="ref-20">Cybernews, <a href="https://cybernews.com/security/encryption-warning-cloudflare/" target="_blank" rel="noopener">“‘No longer a drill’: Cloudflare CEO urges action on NSA encryption warning”</a>.</li>
  <li id="ref-21">The Boston Report, <a href="https://thebostonreport.com/2026/12/03/tech-firms-urge-post-quantum-encryption-nsa-warning-ai-discoveries" target="_blank" rel="noopener">“Tech firms urge post-quantum encryption after NSA warning on AI discoveries”</a>, 3 December 2026.</li>
  <li id="ref-22">Encryption Consulting, <a href="https://www.encryptionconsulting.com/nist-ir-8547-final-pqc-transition/" target="_blank" rel="noopener">“NIST IR 8547 final: post-quantum transition”</a>.</li>
  <li id="ref-23">Keyfactor, <a href="https://www.keyfactor.com/compliance-hub/post-quantum-readiness-for-it-and-software/" target="_blank" rel="noopener">“Post-quantum readiness for IT and software”</a> (CNSA 2.0 dates).</li>
  <li id="ref-24">CycloneDX, <a href="https://cyclonedx.org/capabilities/cbom/" target="_blank" rel="noopener">“Cryptography Bill of Materials (CBOM)”</a>.</li>
  <li id="ref-25">Cloud Security Alliance, <a href="https://labs.cloudsecurityalliance.org/research/csa-research-note-structured-lattice-monoculture-pqc-2026120/" target="_blank" rel="noopener">“Structured-lattice monoculture: AI-found quantum attacks and PQC migration”</a>.</li>
  <li id="ref-26">Nowosci.ai, <a href="https://nowosci.ai/en/article/nsa-cisa-oncd-ai-findings-post-quantum-cryptography" target="_blank" rel="noopener">“NSA, CISA and ONCD say AI firms’ findings affect some cryptography; eight companies back post-quantum shift”</a>.</li>
</ol>