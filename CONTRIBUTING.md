# Contributing

This project is in research and reference-device characterization. You can help by contributing original teardown photos, manufacturer-document links, hardware revision identifiers, connector maps, safe power-disconnected measurements, and reproducible fault reports.

## Evidence policy

Every electrical claim needs a source and evidence class:
- **Manufacturer documented**: official instructions or markings, with URL/page/step.
- **Measured on hardware**: exact model/revision, test instrument, connection state, units and date.
- **Third-party reported**: linked owner observation; do not treat as a universal specification.
- **Inferred**: reasoning and assumptions explicitly separated from proof.
- **Unverified**: hypothesis awaiting evidence.

Never republish another person's proprietary diagrams, images, or text without permission. Link to a source and describe observations in your own words instead.

## Safety boundaries

Do not submit procedures that require exposed mains-voltage probing, bypass thermal protection, defeat protective earth, or use an experimental controller unattended. Keep test setup, fault conditions, and limitations visible.

## Proposed workflow

1. Open an issue identifying the hardware revision, symptom, and evidence type.
2. Attach original photographs or redacted notes, removing personal data and serial numbers where appropriate.
3. Submit small, auditable pull requests that preserve the distinction between measurement and inference.
4. Update the evidence register and documentation whenever a pinout or assumption changes.

License choices are pending; coordinate before contributing significant original code or hardware designs.
