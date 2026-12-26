# Changelog

## 0.1.5 · 2026-12-26

- On Ubuntu, check both guides and compare the install ZIP byte for byte with a fresh build by Skill Publisher 0.8.1.
- Give each build a distinct output key. Require a successful matrix and matching SHA-256 values. Identify missing or malformed digests by build.
- Keep the install ZIP identical to 0.1.4.

## 0.1.4 · 2026-12-26

- Use `ZIP_STORED` for the install archive. The ZIP is larger and has a new checksum. Installed files are identical to 0.1.3.
- Compare ZIP SHA-256 across Ubuntu, macOS and Windows. Fail the comparison for missing, malformed or different hashes.
- Pin the bilingual guide check to Skill Publisher 0.8.0.

## 0.1.3 · 2026-12-26

- Show how to compare the SHA-256 of copied AAC audio in both guides and explain which MP4 data the check excludes.
- Pin the Linux README audit to Skill Publisher 0.7.2 and verify the checked-out commit.
- Keep the installed files and ZIP identical to 0.1.2.

## 0.1.2 · 2026-12-26

- Link English and Russian guides with matching installation, upgrade, usage and build instructions.
- Add a read-only first request, ten prompts and four follow-up conversations per language.
- Explain size limits, audio copying, visual checks and separate subtitles. Check the paired guides on Linux with Skill Publisher 0.7.1.
- Keep all five installed files identical to 0.1.1, including the helper, presets and skill instructions.

## 0.1.1 · 2026-12-15

- Include the MIT notice at the repository root and in the install folder. Declare the license in the skill header.
- Document installation for Antigravity, upgrades, CLI requirements and reproducible ZIP packaging.
- Test the standalone installation outside the checkout, including failure when the bundled recipes are missing.
- Add a two-profile benchmark using generated footage. Configure checks for Linux, macOS and Windows.
- Keep the presets, encoding behavior, command line and public skill name unchanged.

## 0.1.0 · 2026-12-14

- Ship local inspection and compression with FFmpeg, direct recipes and a Python helper.
- Offer voice, stereo, action and Full HD quality profiles. Copy compatible mono or stereo AAC-LC audio in quality mode.
- Check output streams, preserve the input and refuse to overwrite existing output files.
