## Overview

This script implements a secure, end-to-end encrypted terminal chat client that automatically negotiates unique session keys using the Diffie-Hellman protocol. It ensures communication privacy and integrity by encrypting every message with AES-256 and verifying it with HMAC signatures, preventing any third-party access or tampering.

## Key Features

*   End-to-End Encryption (E2EE): The server sees only encrypted data; only the intended recipient can read the messages.

*   Message Integrity: HMAC signatures automatically detect and reject any tampered or corrupted messages.

*   Anti-Replay/Obfuscation: Random "salt" and unique Initialization Vectors (IV) ensure identical messages look different every time they are sent.

*   Automatic Handshake: The client handles the complex cryptographic key exchange automatically upon connection.

## Usage

To start the secure chat, two clients must run the script and connect to the same server IP.
1. Step 1: Start the Client
```bash
python client.py
```
2. Step 2: Terminal Interaction
```Plaintext
Enter Server IP: 192.168.1.5
Choose a username: Alice

[System] Key Exchange started...
[System] Secure Connection Established.
=== Secure Channel Ready ===
Say hello to Bob!

You: Hello Bob, is this channel safe?
[Bob]: Yes, Alice. Our keys are verified.
```
## Functions Description

1. decrypt_message_if_enc  
**End-to-End Encryption (E2EE)**: The server sees only encrypted data; only the intended recipient can read the messages. It checks incoming messages for the specific ENC: tag, verifies the HMAC signature to ensure no tampering occurred, and then decrypts the content using AES-256.
2. receive_messages  
**The Listener.** Runs in the background to handle network traffic. It processes the Diffie-Hellman key exchange handshake and continuously listens for and displays incoming chat messages.
3. start_client  
**The Controller.** The main entry point. It connects to the server, starts the listening thread, and runs the loop that captures your typing, encrypts it, and sends it to the peer.