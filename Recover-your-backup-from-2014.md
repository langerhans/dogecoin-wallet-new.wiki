To decrypt your wallet you should have a file titled like this : `dogecoin-wallet-keys-2014-03-21`

Now you need to open a cli

in linux do:

`openssl enc -d -aes-256-cbc -md md5 -a -in YOUR-dogecoin-wallet-backup-FILENAME -out dogecoin-wallet-decrypted`

in windows do:

`winpty openssl enc -d -aes-256-cbc -md md5 -a -in YOUR-dogecoin-wallet-backup-FILENAME -out dogecoin-wallet-decrypted`

It will ask for your password and voila the key will be in `dogecoin-wallet-decrypted`