# Third-Party Notices

This plugin bundles an Ubuntu 24.04 overlay containing:

- **LibreOffice 24.2.2** — licensed under the Mozilla Public License 2.0
  (MPL-2.0). Source and license details: https://www.libreoffice.org/about-us/licenses/
- **Noto Sans CJK / Noto Serif CJK fonts** — licensed under the SIL Open Font
  License 1.1 (OFL-1.1).
- **DejaVu fonts** — Bitstream Vera license.
- Other Ubuntu 24.04 packages — distributed under their respective licenses;
  license texts are kept in the rootfs under `/usr/share/doc`.

The overlay is merged onto the Ubuntu Base rootfs provided by `lume.runtime.linux`
at install time; this plugin package does not include Ubuntu Base itself.
