# PANDORA Smart Home Dashboard

PANDORA is a Home Assistant dashboard editor packaged as a HACS **Dashboard** repository and exposed as a full-screen Home Assistant custom panel.

## Version 0.1.0 — BASE

This first version deliberately preserves the behavior of the proven K10 Dashboard Studio BASE. Only the product name and the Home Assistant/HACS wrapper were added. The reference YAML is included unchanged in `development_base/K10_BASE_UNCHANGED.yaml`.

## Repository type in HACS

Choose **Dashboard** when adding this repository as a custom HACS repository.

## Installation

1. Upload this folder to a public GitHub repository named `pandora-smart-home-dashboard`.
2. In HACS open the three-dot menu, choose **Custom repositories**, enter the GitHub repository URL, and select **Dashboard**.
3. Download PANDORA through HACS.
4. Add the panel configuration below to `configuration.yaml`.
5. Restart Home Assistant.

```yaml
panel_custom:
  - name: pandora-smart-home-dashboard
    url_path: pandora
    sidebar_title: PANDORA
    sidebar_icon: mdi:creation
    module_url: /hacsfiles/pandora-smart-home-dashboard/pandora-smart-home-dashboard.js
    require_admin: true
```

PANDORA then appears in the Home Assistant sidebar.

## Safety rule

When no user-visible edit is made, the BASE editor continues to export the imported YAML unchanged. No translation engine is active in v0.1.0.

## Development BASE

- `development_base/PANDORA_BASE_v0.1.0.html` — renamed BASE editor
- `development_base/K10_BASE_UNCHANGED.yaml` — untouched reference YAML

## Next planned step

Version 0.2.0 will introduce the translation data model without modifying camera logic.
