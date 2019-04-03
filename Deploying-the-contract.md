# Welcome to the contracts wiki!


## How to deploy the contract over main net

1. NPM
2. Install truffle
3. Get testnet faucet.


Change this code 

https://github.com/upscaletech/contracts/blob/9d0eb12ba1370194a1c1b341a7bfb16048f1df56/shadyc/truffle-config.js#L22

Change this code also

https://github.com/upscaletech/contracts/blob/9d0eb12ba1370194a1c1b341a7bfb16048f1df56/shadyc/truffle-config.js#L23

Now to change the above Line , come up with any random string ,or say pick any random text from a news website not too big and then go to this URL

[BIP 39](https://iancoleman.io/bip39/)

Use the above mnemonic and paste inside the BIP39 mnemonic  input, you will see private address and public address  generated, use any and import it to Meta mask.



run this command 

`truffle deploy --network ropsten` 

It should be done, if not open an issue and you will be assisted.