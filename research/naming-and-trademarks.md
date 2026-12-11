# Naming & trademark limits for a fan-made CNCF recap

Resolves [#4](https://github.com/randax/Cloud-Native-wrapped/issues/4). Researched 2026-12-11.

> **Not legal advice.** This summarises the trademark guidelines the Linux Foundation (LF) and CNCF
> publish, read on the date above. Guidelines are not the law: fair use can allow more than they do, and
> the owner can still object to things the guidelines seem to allow. Where something is uncertain, it is
> flagged **[uncertain]**. If in doubt, email the address given for each owner below.

## TL;DR

| Question | Answer | Confidence |
|---|---|---|
| "Cloud Native" in the product name? | **Yes, as a descriptive phrase.** It is not on LF's list of marks, and CNCF's own style guide treats "cloud native" as an ordinary lowercase term. Do **not** use "CNCF", "Cloud Native Computing Foundation", "CloudNativeCon", "KubeCon" or "Kubernetes" in the name or domain. | Medium-high **[uncertain: USPTO not searched directly]** |
| "Wrapped" in the name? | **Avoid it.** Spotify appears to hold registered "WRAPPED" marks for software and entertainment services. "Unwrapped" is less risky, but don't copy Spotify's look. | Medium **[uncertain: seen only via third-party trademark sites]** |
| Naming projects ("Kubernetes", "Prometheus" …) in cards? | **Yes.** True factual statements like "You merged 12 PRs into Kubernetes" are permitted fair use. Write names exactly as the projects do, add a trademark notice, and don't imply endorsement. | High |
| Project logos from `cncf/artwork` in cards? | **Not without written permission.** LF bans its logos on websites "to promote your … products or services without written permission", and CNCF asks you to "check in with us before using our logo on websites". The repo grants no copyright licence for most logos. Default to **names only (text)**, or email CNCF first. | High that permission is needed |
| Mascots (Phippy & Friends)? | **Yes, with attribution.** They are CC-BY. Credit "phippy.io" with a link, and don't imply endorsement. | High |
| CNCF logo itself? | **No.** Don't use it, and don't put it inside your own logo. | High |
| Disclaimer? | **Required in practice.** There is a "not affiliated" sentence from CNCF, plus a trademark notice. Wording is [below](#suggested-disclaimer-wording). | High |

## 1. Is "Cloud Native" a mark? Can it be in the product name?

- **"Cloud Native" alone is not on LF's list of marks.** The list includes "Cloud Native Computing Foundation®",
  "CNCF®", "CloudNativeCon®", "CloudNativeSecurityCon®", "KubeCon®", "Kubernetes®" and others.
  "Cloud Native" appears only inside longer marks, such as the certification marks "Kubernetes and Cloud Native
  Associate" and "Certified Cloud Native Platform Engineer".
  Source: <https://www.linuxfoundation.org/legal/trademarks>
- **CNCF itself treats "cloud native" as a generic phrase.** Its style guide says: "The words should be lowercase,
  except in organization names like the Cloud Native Computing Foundation". It is set alongside "open source" as
  ordinary vocabulary.
  Source: <https://github.com/cncf/foundation/blob/main/style-guide.md> (§1)
- **There is a precedent for close terms.** In 2008 the USPTO refused Dell's "cloud computing" application as
  generic and descriptive ([InfoWorld](https://www.infoworld.com/article/2178407/dell-loses-bid-for-cloud-computing-trademark-2.html)).
  That is an analogy, not a ruling on "cloud native". **[uncertain]** I did not search USPTO TSDR for a third
  party's "CLOUD NATIVE" filing.
- **What CNCF's brand guidelines do forbid:** "Please don't use our name as a part of your company or service
  name, website name, trade name, or product name" and "Don't use a domain name containing 'cncf' or any
  confusingly similar words." ("Our name" means CNCF / Cloud Native Computing Foundation.)
  Source: <https://www.cncf.io/brand-guidelines/>
- **What LF's guidelines forbid:** "A trademark should not be used as part of your product name" and "…as your
  domain name or as part of your domain name". Correct pattern: "<your product name> for <mark>". Incorrect:
  "<mark> <your product name>".
  Source: <https://www.linuxfoundation.org/legal/trademark-usage>

**Implications**

- "Cloud Native Unwrapped 2026" (or "Cloud-Native …") is fine as a descriptive name.
  **Don't** make it "CNCF Unwrapped", "KubeCon Recap", "Kubernetes Wrapped" or `cncf-*.dev`.
- A tagline such as "Unwrapped — a year-end recap for CNCF contributors" is the referential
  "<product> for <mark>" pattern, which is allowed.
- Avoid looking official: don't copy CNCF's logo shapes or exact brand palette in our own logo.
  CNCF also says "your name and logo should be more prominent than The Cloud Native Computing Foundation name or
  logo" (brand guidelines).
- The hyphen: CNCF style is "cloud native" without one. "Cloud-Native" is fine for us, and arguably *helps* the
  name read as descriptive rather than as CNCF's own name.

### Side finding: "Wrapped" is Spotify's

The repo is named `Cloud-Native-wrapped`. Third-party trademark sites list Spotify AB as owner of registered
**WRAPPED** marks: Reg. No. 5695235 (classes 38/41/42, registered 2019) and Reg. No. 7763897 (classes 9/41,
registered 2025), with more applications pending. **[uncertain]** I could not open USPTO TSDR or Justia (403) to
confirm current status. Sources: [Justia owner page](https://trademarks.justia.com/owners/spotify-ab-2371932/page2),
[trademarkdir 98975690](https://trademarkdir.com/trademark/wrapped-98975690).

Recommendation: keep "Wrapped" out of the public product name and domain. The repo slug is low-stakes, but
consider renaming it before launch. "Unwrapped" is a different word and a common English term, so it is lower
risk. Even so, don't use Spotify's visual style (its gradients and fonts), its "Wrapped" wording in copy, or
"like Spotify Wrapped" in marketing.

## 2. Referring to project names (Kubernetes, Prometheus, Envoy, Helm …)

Many project names are registered LF marks: Kubernetes®, Prometheus®, Envoy®, Helm®, KubeCon® and others
([LF list](https://www.linuxfoundation.org/legal/trademarks)). Kubernetes is "a Series of LF Projects, LLC", and
the [LF Projects trademark policy](https://lfprojects.org/policies/trademark-policy/) uses the same terms as LF's.

**Allowed:**
- "You may make fair use of word marks to make true factual statements." (LF and LF Projects.)
  "You contributed to Kubernetes, Prometheus and Envoy in 2026" is exactly this.

**Rules to follow:**
- **No implied endorsement:** "fair use does not permit you to state or imply that the owner of a mark produces,
  endorses, or supports" you (LF).
- **Trademark notice:** "Even when making fair use of a trademark, you should acknowledge the owner of the
  trademark with a trademark notice". A notice "should be used on the most prominent and/or first appearance of
  each mark" (LF). For a site with dozens of project names, use a footer trademark notice plus ® on prominent
  first uses. That is common practice. **[uncertain]** The guidelines don't say whether a footer alone is
  enough.
- **Don't alter marks:** "A mark should not be combined with any other mark, hyphenated, abbreviated or
  displayed in parts" (LF). So no "Kubernetes-Wrapped", "PromStats" or "K8s Unwrapped" as feature names. The
  CNCF style guide accepts "K8s" in prose, but stick to full names in UI headings.
- **Use each project's own spelling and capitalisation** (containerd, gRPC, KEDA). See
  <https://www.cncf.io/projects/> and style guide §3.
- **Don't say "certified".** "Do not refer to a product or service as being certified under any of The Linux
  Foundation's marks" (LF). Certified Kubernetes and the CKA/CKAD/CKS marks are compliance marks with their own
  rules. Don't put them on cards (e.g. "Certified Kubernetes Contributor" badges are a no).
- **Badge names:** avoid playful titles built on marks ("Kubestronaut", "Kubernetes Hero").
  Kubestronaut is a CNCF programme with its own artwork in `cncf/artwork/other/kubestronaut`.
  Use our own vocabulary instead ("Top reviewer", "Polyglot contributor").

## 3. Project logos and the `cncf/artwork` repo

**Licence status of the repo:**
- GitHub reports the licence as `NOASSERTION`. [`LICENSE.md`](https://github.com/cncf/artwork/blob/main/LICENSE.md)
  is not a copyright licence. It says "All artwork in this repo is made available under the Linux Foundation
  trademark usage guidelines" and quotes the passage on avoiding implied endorsement.
- README, "Trademark and Logo Policy": "Use of any trademark or logo is subject to the trademark policy available
  at https://www.linuxfoundation.org/trademark-usage … Questions? Please email info@cncf.io."
- Exceptions with real copyright licences:
  - The Kubernetes logo files in `kubernetes/kubernetes/logo` are "licensed under a choice of either Apache-2.0 or
    CC-BY-4.0" ([LICENSE](https://github.com/kubernetes/kubernetes/blob/master/logo/LICENSE)). Their
    [usage_guidelines.md](https://github.com/kubernetes/kubernetes/blob/master/logo/usage_guidelines.md) still
    puts them under the LF trademark guidelines. It only adds "permission is granted to modify the Kubernetes mark
    for non-commercial uses such as t-shirts and stickers."
  - The OpenTofu artwork is MPL-2.0 plus the LF policy.
  - A copyright licence does **not** grant trademark rights. The Kubernetes logo is a registered trademark
    (US Reg. No. 4816320).

**What the guidelines say about logos on websites:**
- LF: "Do not use a logo of The Linux Foundation on posters, brochures, signs, websites, or other marketing
  materials to promote your events, products or services without written permission from The Linux Foundation."
- LF: "A logo should not be displayed with color variations, or with other elements superimposed on top of the
  logo." "A trademark should not be incorporated into your company's logos or designs."
- CNCF: "Please check in with us before using our logo on websites, products, packaging, manuals". Also:
  "we don't generally allow third parties to make, sell, or give away anything with our name or logo on it".
  Shareable PNG recap cards carrying project logos come close to "giving away" branded items.
- LF does permit "a trademark or logo … as a link to the home page" of the project. That is narrow, and it does
  not cover decorative use inside a shareable card image.

**Recommendation**
1. **v1 default: no project logos.** Show project names as text, with our own neutral visual identity per project
   (colour chip, monogram, generic icon). This is fully compliant without asking anyone.
2. **Optional upgrade:** email `info@cncf.io` (artwork/brand questions) and/or `trademarks@linuxfoundation.org`.
   Ask for written permission to show unmodified official project logos, as identifiers only, in cards for a
   non-commercial open-source recap. Allow a few weeks for a reply, so ask now if this matters for the late-December
   launch. If granted, use the official colour/black/white variants unmodified (no recolouring to fit a theme,
   nothing overlaid, clear space kept), and keep the disclaimer on every card.
3. **Never use the CNCF logo** (or CNCF certification/programme logos) in the product UI, our logo or the cards.

## 4. Mascots (Phippy & Friends)

- [cncf.io/phippy](https://www.cncf.io/phippy/): the characters are owned by the Linux Foundation for CNCF and are
  "licensed under the Creative Commons Attribution License … you can remix, transform, and build upon the material
  for any purpose, even commercially." For attribution, "include the text 'phippy.io'" and, online, "include a
  link to https://phippy.io".
- Goldie is based on Renee French's Go Gopher, which is CC-BY 3.0. Credit Renee French too if Goldie is used.
- Phippy is not on LF's trademark list as of today.
- The assets are in `cncf/artwork/other/phippy-and-friends`. Several map to projects: Captain Kube → Kubernetes,
  Obee → Cilium, Owlina → OPA, Zee → etcd, Falkey → Falco, Ky → Kyverno, and others.

**This is the safest way to get project-flavoured art into the cards:** a contributor to etcd could get Zee on
their card. Conditions: include the attribution (footer and the card's alt text or credit line), don't make the
mascots say or do things that imply CNCF endorses the site, and keep the disclaimer.
**[uncertain]** CC-BY covers copyright only. CNCF could still object to a use it sees as implying affiliation.
The disclaimer is what protects against that.

The Ashley McNamara "CNCF & Go Gophers" illustrations in `cncf/artwork` carry no stated licence. Don't use them.

## Suggested disclaimer wording

Short version, on **every shareable card** (small print):

> Unofficial fan project · not affiliated with or endorsed by CNCF or the Linux Foundation

Site footer, and in the README:

> Cloud-Native Unwrapped is an independent, open-source fan project. It is not affiliated with, endorsed by, or
> otherwise sponsored by the Cloud Native Computing Foundation (CNCF), the Linux Foundation, LF Projects, or any
> CNCF project. Contribution data comes from public GitHub activity.
>
> The Linux Foundation® has registered trademarks and uses trademarks. For a list of trademarks of The Linux
> Foundation, please see its [Trademark Usage page](https://www.linuxfoundation.org/legal/trademark-usage).
> Kubernetes®, Prometheus®, Envoy®, Helm® and other project names are trademarks of The Linux Foundation and are
> used here only to identify the projects. CNCF® and Cloud Native Computing Foundation® are registered trademarks
> of The Linux Foundation. All other trademarks are the property of their respective owners.
>
> Phippy and Friends characters by the CNCF, licensed CC-BY ([phippy.io](https://phippy.io)).

Where the wording comes from:
- The "not affiliated with or otherwise sponsored by CNCF" phrasing follows the brand guidelines' recommended
  statement: "[Title] is not affiliated with or otherwise sponsored by CNCF."
- The trademark sentence follows the notice LF uses on its own sites, e.g. the LF Projects footer on kubernetes.io.
- Only add the Phippy line if mascots are used. If the name keeps "Unwrapped", consider adding "Not affiliated
  with Spotify." (The Wrapped mark is Spotify's.)

## Contacts

- CNCF brand/artwork: info@cncf.io
- LF trademarks: trademarks@linuxfoundation.org
- LF Projects (e.g. Kubernetes): trademarks@lfprojects.org

## Sources

- Linux Foundation Trademark Usage: <https://www.linuxfoundation.org/legal/trademark-usage>
- Linux Foundation list of marks: <https://www.linuxfoundation.org/legal/trademarks>
- LF Projects trademark policy: <https://lfprojects.org/policies/trademark-policy/>
- CNCF brand guidelines: <https://www.cncf.io/brand-guidelines/>
- CNCF style guide: <https://github.com/cncf/foundation/blob/main/style-guide.md>
- cncf/artwork README and LICENSE.md: <https://github.com/cncf/artwork>
- Kubernetes logo licence and usage guidelines: <https://github.com/kubernetes/kubernetes/tree/master/logo>
- Phippy & Friends licence: <https://www.cncf.io/phippy/>
- Spotify WRAPPED marks (third-party aggregators, unverified in TSDR): <https://trademarks.justia.com/owners/spotify-ab-2371932/page2>,
  <https://trademarkdir.com/trademark/wrapped-98975690>
- Dell "cloud computing" refusal (analogy only): <https://www.infoworld.com/article/2178407/dell-loses-bid-for-cloud-computing-trademark-2.html>
