# [Iraqi block cipher](https://en.wikipedia.org/wiki/Iraqi_block_cipher)

A block cipher published in C source code form by anonymous FTP upload around July 1999, and widely distributed on Usenet. It is a five round unbalanced Feistel cipher operating on a 256 bit block with a 160 bit key.
A comment suggests that it is of Iraqi origin. However, like the S-1 block cipher, it is generally regarded as a hoax, although of lesser quality than S-1.


Source code downloaded from [http://www.mavi1.org/web_security/cryptography/ibc/ (archived)](https://web.archive.org/web/20101027220132/http://www.mavi1.org/web_security/cryptography/ibc/)

## Usage

Clone the repo and `make` - running `./ibc` should result in the following output:


```
Plaintext :0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 
Ciphertext :B 58 52 F 6A 3C 1E 63 70 46 16 73 57 BC 68 CD BF 7C E0 8F 15 54 3A E5 59 96 55 54 83 43 E 86 
Plaintext :0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 

```
