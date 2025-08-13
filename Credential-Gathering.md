# Source Code
The source code for this collector is located here: https://github.com/m0xr4/PillageSuite-Collectors/tree/main/gather_creds

# Tool Usage

`ldap_enumerator.exe <domain_controller> [-dn base_dn] [-m mode] [-u username] [-p password] [-s]`

<img width="800" height="140" alt="image" src="https://github.com/user-attachments/assets/956e66b6-7cc5-4838-a4ae-b57d2b881335" />


# Build the Source
`cargo build --release`

# NOTE
This will create 3 separate jsonl files. make sure to pack them into a zip for the import in Pillage Suite. For more Information, consult this page: https://github.com/m0xr4/PillageSuite/wiki/Data-Imports#import-active-directory-data