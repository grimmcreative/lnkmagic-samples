# LNKmagic - Sample .lnk Files

Sample Windows Shell Link (.lnk) files for testing [LNKmagic](https://apps.apple.com/app/lnkmagic) — a macOS utility that opens Windows network shortcuts.

## Files

| File | Target Path | Expected SMB URL |
|------|------------|-----------------|
| `Sample_NetworkShare.lnk` | `\\fileserver\documents` | `smb://fileserver/documents` |
| `Sample_ProjectFolder.lnk` | `\\fileserver\projects\2024\annual-report` | `smb://fileserver/projects/2024/annual-report` |
| `Sample_SharedFiles.lnk` | `\\company-server\shared files\Team Documents\Meeting Notes` | `smb://company-server/shared%20files/Team%20Documents/Meeting%20Notes` |

## How to Test

1. Download a `.lnk` file from this repository
2. Double-click the `.lnk` file — macOS will open it with LNKmagic
3. LNKmagic parses the binary Shell Link format and extracts the network path
4. The app converts the Windows UNC path to an SMB URL and opens it via Finder

**Expected behavior:** Since the sample files point to fictional servers, Finder will show a connection dialog or a "server not found" message. This confirms that LNKmagic correctly parsed the `.lnk` file and attempted to open the extracted SMB path.

## About the Format

Windows `.lnk` files use the [Microsoft Shell Link Binary Format (MS-SHLLINK)](https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-shllink). These sample files contain valid Shell Link headers, LinkInfo sections, and CommonNetworkRelativeLink structures with UNC network paths.
