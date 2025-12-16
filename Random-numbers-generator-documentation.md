## Overview  

This script implements a custom, cryptographically secure pseudo-random number generator powered by the modern SHA-3 (Keccak) algorithm. It aggregates entropy from diverse system sources—such as file changes, network traffic, and hardware sensors—to feed a robust HMAC-DRBG engine without relying on the standard secrets library.

## Key Features  

*    HMAC-DRBG Engine: Uses a deterministic random bit generator structure based on HMAC-SHA3-256 for standard-compliant security.
*    Multi-Source Entropy: Harvests unpredictability from file modifications, network packet fluctuations, mouse movements, and screen content.
*    Automatic Reseeding: Automatically refreshes its internal cryptographic state after a set number of calls to prevent long-term state compromise.
*    Keccak Core: Built entirely on the modern SHA-3 hashing standard, avoiding older algorithms like MD5 or SHA-1.

## Usage

1. Generate Random Bytes
```bash
python csprng.py --bytes 32
```  
Terminal Output
```Plaintext
a25ede5d7c8a2772af3b598cde9fae74f731654d666e3ca50871e0d5e65653a0
```
2. Generate random integer
```bash
python csprng.py --bits 256
```  
Terminal Output
```Plaintext
73991118365346243975313113063859176001817496131334561737795808543359775403263
```
## Core Components

1. HMAC_DRBG_SHA3  
A class that manages the internal cryptographic state (K and V) and produces the raw random bytes. It uses HMAC-SHA3-256 to update its state unpredictably every time a number is generated.
2. collect_..._entropy  
A family of functions that "listen" to the system environment. They capture unpredictable data from disk I/O, network packet timing, and user inputs (mouse/screen) to ensure high-quality randomness.
3. prepare_iv_list  
It processes any optional user-provided strings into standardized 32-byte hashes and automatically fills any remaining gaps with system randomness (os.urandom) to guarantee a complete and uniform set of 50 entropy blocks.
4. build_seed  
Aggregates raw noise from all available collectors (files, hardware, network, time), mixes them together using SHA3-512, and produces a clean 32-byte seed to initialize the generator.
5. KeccakBasedCSPRNG  
The main user-facing class. It handles the reseeding schedule, manages the underlying engine, and provides easy-to-use methods for getting random integers, bytes, or ranges.
