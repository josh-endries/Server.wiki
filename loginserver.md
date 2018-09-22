login_server is a struct that contains servermanager and clientmanager, which do the actual work

## ClientManager

Seems to just maintain a list of clients; uses separate opcodes for Titanium client and SoD (and newer?) clients.

Uses a EQ::NET::EQStreamManager instance, OnNewConnection creates a Client and adds to list.

Process scans the list and evicts problematic clients.
