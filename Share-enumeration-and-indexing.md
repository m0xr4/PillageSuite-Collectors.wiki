# Source Code
The source code for this collector is located here: https://github.com/m0xr4/PillageSuite-Collectors/tree/main/net-enum

# Tool Usage

`net-share-enumeration.exe --target <target_or_file> [--max-depth <depth>] [--output <file.jsonl>] [--max-entries <limit>] [--debug] [--share-enum] [--shares <file>]`

<img width="900" height="140" alt="image" src="https://github.com/user-attachments/assets/903fc1fe-0b35-45f7-89a0-2bf4a66c7e34" />


# Build the Source
`cargo build --release`

# NOTE
This will create 1 jsonl file which can be directly imported using Pillage Suite.