# Source Code
The source code for this collector is located here: https://github.com/m0xr4/PillageSuite-Collectors/tree/main/gather_creds

# Tool Usage

`gather_creds.exe [OPTIONS] --search-strings <SEARCH_STRINGS> --files-to-search <FILES_TO_SEARCH> --output-dir <OUTPUT_DIR>`

<img width="700" height="140" alt="image" src="https://github.com/user-attachments/assets/f5216b56-0108-48a7-a757-3c7c8c9f20cf" />


# Build the Source
`cargo build --release`

# NOTE
This is not actually a collector which outputs can be imported to Pillage Suite but rather a standalone Tool to execute the [Credential Gathering functionality from Pillage Suite](https://github.com/m0xr4/PillageSuite/wiki/Credential-Gathering). The HTML Report will be created, just like when you use the feature via Pillage Suite.