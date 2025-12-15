# Secure Chat Server (DH Orchestrator)

This script acts as the central hub for a secure, two-party chat application. It manages network connections and orchestrates the Diffie-Hellman key exchange process, allowing two clients (Alice and Bob) to establish a secure communication channel.

## Overview

The server listens for incoming connections and waits until exactly two clients join. Once both parties are connected, the server utilizes the **Diffie-Hellman Implementation** module to generate cryptographically secure parameters ($p$ and $g$) and distributes them to both clients. It then acts as a relay for public keys and encrypted messages.

## Key Features

*   **Automatic Network Discovery:** Automatically detects the local IP address (LAN) to host the server, falling back to `127.0.0.1` if offline.
*   **Centralized Parameter Generation:** Offloads the heavy computational work of generating Safe Primes ($p$) and generators ($g$) from the clients to the server.
*   **Connection Management:** Strictly limits the session to 2 clients to ensure a one-on-one secure channel.
*   **Protocol Handling:** Manages the handshake workflow:
    1.  Wait for 2 clients.
    2.  Generate and broadcast $p, g$.
    3.  Exchange Public Keys between clients.
    4.  Relay chat messages.

## Requirements

This script depends on the Diffie-Hellman module created previously.

1.  Ensure you have the folder structure matching the import in the code:
    `podstawa_krypto/df_imp/implementation.py`
2.  Alternatively, adjust the import line inside the script (`import podstawa_krypto.df_imp.implementation as imp`) to match your current project structure.

## Usage

Run the server script using Python. It will display the IP address and Port you should share with the clients.

```bash
python server.py
Server running on 192.168.1.15:65432
Connection from ('192.168.1.20', 50321)
Connection from ('192.168.1.25', 51002)

Starting Key Exchange...
[DH] Generated parameters p: ... and g: ...
Exchanging Public Keys...
```