## for Users:
1) Please make sure you have at least 1 recent backup of your `wallet.dat` handy, and that the previous SHIELD v2 client is closed.
2) Download the relevant [SHIELD v3 binary](https://github.com/ShieldCoin/SHIELD/releases/tag/stable) ([beta](https://github.com/ShieldCoin/SHIELD/releases/tag/v3.0-beta)) for your OS and extract it with [7zip](http://www.7-zip.org/download.html).
3) If you have used Tor nodes with your QT wallet, you will need to change your `SHIELD.conf` file and change the `tor=` line to `onion=`.
4) (Optional): Download and extract the [bootstrap](https://github.com/ShieldCoin/SHIELD/releases/tag/bootstrap) with [7zip](http://www.7-zip.org/download.html) to synchronise your wallet faster.
5) Open the QT binary and wait for the headers and blocks to sync automatically.

## for Exchanges:
1) Backup the `wallet.dat` and the `SHIELD.conf` files from the data directory:

   >[Linux] --- `~/.SHIELD/`

   >[Windows] --- `%appdata%\SHIELD\`

   >[Mac] --- `/Library/Application Support/SHIELD`

2) Clear the contents of the data directory except for `SHIELD.conf` and `wallet.dat`.
3) Download the [source code](https://github.com/ShieldCoin/SHIELD) and compile, or download the relevant [SHIELD v3 binary](https://github.com/ShieldCoin/SHIELD/releases/tag/stable) ([beta](https://github.com/ShieldCoin/SHIELD/releases/tag/v3.0-beta)) for your OS.
4) Change any `tor=` lines in `SHIELD.conf` to `onion=`.
5) Remove any `gen=` lines from `SHIELD.conf`.
6) [Optional]: To create standard “S”-prefix addresses, add the line `addresstype=legacy` to the `SHIELD.conf` file. Script “E”-prefix addresses are otherwise the default.
7) [Optional]: To call certain “legacy” rpc functions, you may need to add the line `deprecatedrpc=accounts` to the `SHIELD.conf`
8) (Optional): Download and extract the [bootstrap](https://github.com/ShieldCoin/SHIELD/releases/tag/bootstrap) to synchronise your wallet faster.
9) Open the binary and wait for the headers and blocks to sync automatically.

## for Pools:
1) Backup the `wallet.dat` and the `SHIELD.conf` from the data directory (the default locations are the following but pools that host multiple SHIELD algorithms would have custom paths):

   >[Linux] --- `~/.SHIELD/`

   >[Windows] --- `%appdata%\SHIELD\`

   >[Mac] --- `/Library/Application Support/SHIELD`

2) Clear the contents of the data directory/directories except for `SHIELD.conf` and `wallet.dat`.
3) Download the [source code](https://github.com/ShieldCoin/SHIELD) and compile, or download the relevant [SHIELD v3 binary](https://github.com/ShieldCoin/SHIELD/releases/tag/stable) ([beta](https://github.com/ShieldCoin/SHIELD/releases/tag/v3.0-beta)) for your OS.
4) Change any `tor=` lines in `SHIELD.conf` to `onion=`.
5) Remove any `gen=` lines from `SHIELD.conf`.
6) Make sure there is an `algo=` line in `SHIELD.conf` for the algorithm of this daemon's stratum; the choices are `x17, scrypt, myr-gr, lyra2v2, blake2s, x16s`. (e.g. `algo=x16s`)
7) **For YiiMP pools that are not on the very latest source code, the line `addresstype=legacy` is required in the `SHIELD.conf` file, otherwise mined funds may be lost!** (This may also apply to non-YiiMP pools, but is likely YiiMP-specific.)
8) **YiiMP pools require the line `deprecatedrpc=accounts` in the `SHIELD.conf` file for normal functions.** (This may also apply to non-YiiMP pools.)
9) YiiMP pools that hosted the v2 client required `Daemon > RPC type` to be set to “PoS”. **This setting needs to be changed to “PoW”** for SHIELD v3. (This may also apply to non-YiiMP pools.)
10) **YiiMP pools should have `Settings > Has getinfo` and `Settings > Use segwit` checked.**
11) (Optional): Download and extract the [bootstrap](https://github.com/ShieldCoin/SHIELD/releases/tag/bootstrap) to synchronise your wallet faster.
12) Open the binary/binaries and wait for the headers and blocks to sync automatically.
