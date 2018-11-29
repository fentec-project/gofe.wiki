## What is _functional encryption_ (FE)?
Functional encryption overcomes all-or-nothing limitations of
classical encryption schemes where the relationship _dec(enc(x)) = x_
holds. In FE, decryption does not output _x_  but _f(x)_ for some
function _f_, e.g. _dec(enc(x)) = f(x)_. To be precise, all FE 
schemes require derivation of a special key _f<sub>key</sub>_ used for
decryption, so the relationship is actually _dec(enc(x),
 f<sub>key</sub>) = f(x)_.

### About the function _f_
For practical purposes, the function _f_ cannot be arbitrary. Instead, existing FE 
schemes are tailored for specific classes of functions. So far, efficient FE schemes
only exist for linear and quadratic polynomials. Although FE schemes based on
multi-linear maps and indistinguishability obfuscation that support more general
functions already exist in theory, currently they are far from being practical.

GoFE and CiFEr offer different implementations of these two classes of FE schemes:
* **Inner product** schemes  where _f: **x** &rarr; = <**x**, **y**> = 
x<sub>1</sub>y<sub>1</sub> + ... + x<sub>n</sub>y<sub>n</sub>_. 
Here **x** and **y** are vectors, e.g. **x** = (x<sub>1</sub>, ..., x<sub>n</sub>)
and **y** = (y<sub>1</sub>, ..., y<sub>n</sub>). One of the vectors,
let's say **x**, is encrypted. The decryption gives us 
the inner product <**x**, **y**>, and we learn nothing about the original 
vector **x** (other than what can be learned from the function itself). 
* **Quadratic polynomials** schemes where _f: (**x**,**y**) &rarr; &Sigma;<sub>i,j</sub>
 f<sub>i,j</sub>x<sub>i</sub>y<sub>j</sub>
= **x<sup>T</sup>** F **y**_,
**x** and **y** are vectors, and _F = (f<sub>i,j</sub>)_ is a matrix.

Note that function _f_ does not need to be known prior to encryption, 
as it is only relevant for decryption.
 
## Who participates in FE?
FE schemes involve the following three entities:

 * *Encryptor* - an entity that encrypts the data, and sends the cipher to decryptor.
 * *Decryptor* - an entity that decrypts the data received from encryptor.
 * A *trusted entity* that generates cryptographic keys for encryption (master keys) and decryption (FE keys).

### Single input and multi input schemes
With respect to the number of encryptors and the nature of
 function _f_, we divide FE schemes into:
* _single input_ schemes, where a single encryptor encrypts data *x* and 
a single decryptor that computes *f(x)*. 
* _multi input_ schemes where there are *n* encryptors, each encrypting their
 own data *x<sub>i</sub>*, and 
 function _f = f(x<sub>1</sub>, . . . , x<sub>n</sub>)_ computed by a 
 single decryptor. Multi input schemes make FE well suited for 
 many interesting real life problems such as data mining over encrypted data.

Every multi input scheme operates on a series of instances of a particular
underlying single input scheme. All GoFE and CiFEr implementations of multi input schemes
are based on the work of _Abdalla et. al._ ([paper](https://eprint.iacr.org/2017/972.pdf)).

## Security levels of FE schemes
With respect to assumptions in security proofs of FE schemes, we differentiate between schemes with:
* **selective security under chosen-plaintext attacks** (s-IND-CPA security) schemes, which are secure against selective adversaries. This means the adversary in
 the security game commits to the challenge (messages _m0_ and _m1_) before seeing public 
parameters of the scheme.
* **adaptive security under chosen-plaintext attacks** (IND-CPA security) schemes, which make no such assumption and achieve full security.