# Formivy

Official distribution repository for Formivy on Windows x64.

Installers, update packages and SHA-256 checksums will be attached to GitHub Releases. No application source code is stored here.

There is no public release yet. Local installer builds currently contain the update-management foundation; file conversion is not implemented.

## Verify a download

Download `SHA256SUMS` from the same release as the installer. Run `Get-FileHash -Algorithm SHA256 -LiteralPath .\youpzdev.Formivy-win-x64-Setup.exe` in PowerShell and compare the complete hash with the installer entry in `SHA256SUMS`.

Checksums detect corrupted downloads. They do not replace publisher code signing.
