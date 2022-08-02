To use the CPU Miner create a .bat file with the following command below.

minerd -o stratum+tcp://137.184.37.95:3032 -u (your-wallet-address) -p anything

Get your wallet address with the getaccountaddress "" command from the wallet's console.

For example my code would like this with my wallet.

minerd -o stratum+tcp://137.184.37.95:3032 -u AX1mbHpFsVhH8Qkosa1qmik4iQacZMt5FL -p anything

To add more CPU just add --threads=(the number of cpu)

minerd -o stratum+tcp://137.184.37.95:3032 -u AX1mbHpFsVhH8Qkosa1qmik4iQacZMt5FL -p anything --threads=5