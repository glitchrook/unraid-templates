# Unraid Templates

Docker application templates maintained by **glitchrook** for [Unraid](https://unraid.net/) and Community Applications.

## Applications

| Application | Description | Template | Project |
|---|---|---|---|
| **Hugging Raid** | Self-hosted archiver and web library for Hugging Face models (real files only, SHA-256 manifests, spin-down friendly cache). | [`templates/hugging-raid.xml`](templates/hugging-raid.xml) | [glitchrook/hugging-raid](https://github.com/glitchrook/hugging-raid) |

## Repository layout

```text
.
├── LICENSE           # MIT licence
├── README.md
├── ca_profile.xml    # Community Applications maintainer profile
├── glitchrook.jpeg   # Maintainer icon
├── icons/            # Per-application icons
├── screenshots/      # Per-application screenshots
└── templates/        # Unraid v2 Docker XML templates (one file per app)
```

## Installing on Unraid

### Via Community Applications (recommended once published)

Open the **Apps** tab in the Unraid WebUI, search for the application name, and click **Install**.

### Manual / local testing

1. Download the desired template XML from `templates/<app>.xml` into `/boot/config/plugins/dockerMan/templates-user/my-<app>.xml` on your Unraid flash drive.
2. In the Unraid WebUI, open **Docker -> Add Container** and select the template from the **Template** dropdown.
3. Adjust paths, ports and optional variables, then click **Apply**.

## Development note

This repository is maintained privately and published to GitHub as squashed snapshots, so the public commit history is intentionally compact.

## Licence

MIT — see [`LICENSE`](LICENSE).
