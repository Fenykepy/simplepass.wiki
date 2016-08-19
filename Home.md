# SimplePass user manual

## Introduction

SimplePass is an online password manager.
 * It allows you to store password, private notes and bank cards in a keychain.
 * It offers a way to copy fields to clipboard without displaying them.
 * It works in any modern device with a modern browser supporting webCrypto API.

Keychain is stored encrypted server side. All encryption / decryption phases run on the client.
This means the server has no access to the content of your keychain.

## Get started

At first you need a running instance of SimplePass.
The project official running instance is here:
https://simplepass.phiroom.com/

You also can run a instance of SimplePass on your own server, see INSTALL.md in main repository.

### Create an account

You'll need to subscribe on the running instance of your choice.
To do so, go to the [sign up page](https://simplepass.phiroom.com/signup/) or click on `Sign up` or `Get started` button on home page.

 * Set your username, a valid email address and a login password;
 * Validate to create the account.

### Set your master passphrase

Second step is to set up a master passphrase:
 * This passphrase will be used to encrypt and decrypt your keychain;
 * Make it strong and keep it secret;
 * Never share it with anybody, even a simplepass team member;
 * Don't loose it, there is no way to get it back, you would loose your keychain with it.

### Add a new entry

To add new entry to your keychain, simply click `Add` button in the right on toobar, then choose which kind of entry you wish to add (password, private note or bank card).

Fulfill the form, all fields are optional except title one.

### See your entries

 * You can see all your passwords selecting `Passwords` item in left bar;
 * You can see all your passwords selecting `Passwords` item in left bar;
