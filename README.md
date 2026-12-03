# Tamin E-Prescription API Skill

[راهنمای فارسی](README.fa.md)

An independent English-language developer skill for building applications against the official e-prescription APIs of Iran's Social Security Organization (Tamin). It covers clinician authorization with PKCE, patient eligibility, drug and service catalogs, prescription submission and recovery, referrals and feedback, nursing, and facility fulfillment.

The [complete skill](plugins/tamin-api/skills/tamin-api/SKILL.md) includes pilot and production contracts, payload mappings, and technical-session findings that the written manuals do not capture. It can be used in any project and contains no runtime code, MCP server, or Tamin credentials. Installing it adds instructions to your agent. Tamin onboarding, an authorized clinician or facility account, and the appropriate environment access are separate prerequisites for live calls.

## Install in Codex

### Skill only

Clone this repository and run the following command at its root. Start a new Codex session and select `$tamin-api`.

```sh
mkdir -p "${CODEX_HOME:-$HOME/.codex}/skills" &&
  cp -R plugins/tamin-api/skills/tamin-api "${CODEX_HOME:-$HOME/.codex}/skills/"
```

Team members can also put the skill directory under `.agents/skills/` in their project. See the [Codex skills documentation](https://developers.openai.com/codex/skills).

### Plugin

Use a recent Codex CLI. The command below registers the GitHub marketplace and installs the plugin.

```sh
codex plugin marketplace add mehdiqor/tamin-eprescription-api && codex plugin add tamin-api@tamin-api-tools
```

To test a checkout as a local marketplace, run the same command with `.` in place of `mehdiqor/tamin-eprescription-api` from the repository root. In ChatGPT desktop, you can also select **Tamin API Tools** in the Plugins Directory and install **tamin-api** after adding the marketplace. See [OpenAI's plugin packaging and marketplace documentation](https://developers.openai.com/plugins/build/plugins).

## Example requests for the agent

- “Use the Tamin API skill to design the clinician PKCE callback and identify what we should verify about token renewal in the pilot.”
- “Review this medication mapper against Tamin's catalog, preserving generic codes and product codes separately.”
- “Plan a pilot test for referral feedback and show how to prove which ID links to the original referral.”

## API sources of truth

These three files live at the repository root and are the primary references for the Tamin API contract and request examples.

| File | Use |
| --- | --- |
| [source.pdf](source.pdf) | Tamin's official Electronic Prescription Services Guide v1.9.7 (Solar Hijri 1405/04/20). Check endpoint contracts, environments, and field semantics here. |
| [Insomnia.json](Insomnia.json) | Import into Insomnia to inspect request layouts and sample flows. |
| [postman.json](postman.json) | Import into Postman to inspect and reproduce the request examples in your authorized environment. |

Use the PDF for the documented contract and the collections for concrete request examples. When the contract and a sample disagree, confirm the behavior in the authorized pilot before adopting it. The collections use variables for credentials and string identifiers and zero placeholders for redacted numeric identifiers. Supply values provisioned for your environment before sending requests. The upstream PDF retains its own examples. The [skill](plugins/tamin-api/skills/tamin-api/SKILL.md) also preserves findings from the technical session and labels the observations that still need pilot confirmation. Facility fulfillment may require the separate Paraclinic Web API Guide v2.0.4.

## Repository layout

```text
.agents/plugins/marketplace.json             Codex marketplace catalog
plugins/tamin-api/plugin.json               Plugin manifest
plugins/tamin-api/skills/tamin-api/SKILL.md  Bundled skill
source.pdf                                  Official API guide
Insomnia.json                               Insomnia collection
postman.json                                Postman collection
```

The marketplace catalog points to `./plugins/tamin-api`, which is the plugin root. Inside that package, `skills/tamin-api/` is the folder for the skill it bundles. The plugin and skill have the same name and serve different roles.

## Publish and maintain

1. Create a GitHub repository and choose a license for the original skill and packaging. Include the three root API references, both READMEs, the marketplace catalog, and the plugin package. Review sample credentials and identity data in the collections and confirm redistribution rights before making the files public.
2. Test installation from a fresh checkout, then tag the tested manifest version.
3. For an OpenAI Plugins Directory listing, package the contents of `plugins/tamin-api/` as a ZIP with `plugin.json` at its root. Use the OpenAI submission portal with a verified developer identity, provide the listing metadata and icon, and submit for review. A GitHub marketplace can be used independently of the directory review process. Follow the [OpenAI plugin submission guide](https://developers.openai.com/plugins/deploy/submission).

When updating the skill, record the Tamin document version and the evidence behind any changed endpoint behavior. Keep the GitHub copy and the global Codex copy synchronized when distributing a new version.