# Discrete Mathematics, Number Theory and Cryptography

Small Jupyter notebooks that I wrote for a university course on discrete mathematics, number theory and cryptography in the winter semester 2023/2024. Each notebook implements one algorithm or solves one exercise.

## What is inside

### Number theory

| Notebook | What it does |
|---|---|
| `GreatestCommonDivisor.ipynb` | Greatest common divisor of two numbers by trying every possible divisor. |
| `Euclidean_Algorithm.ipynb` | Extended Euclidean algorithm: the gcd of a and b, and the numbers s and t with s·a + t·b = gcd(a, b). Puts the larger number first. |
| `Euclidean_Algorithm_v1.0.ipynb` | The same algorithm, but it keeps the two numbers in the order they were entered. |
| `Constructing_Base_b_Expansions.ipynb` | Writes a decimal number in base b (for bases up to 10). |
| `THE_CHINESE_REMAINDER_THEOREM.ipynb` | Solves a system of congruences x ≡ aᵢ (mod nᵢ) with the Chinese remainder theorem. The inverses come from the extended Euclidean algorithm. |
| `square_and_multiply.ipynb` | Modular exponentiation aᵇ mod n with the square-and-multiply method. |
| `Miller_Rabin_towards_a_usable_primality_test.ipynb` | Miller–Rabin primality test, tried on one prime (1723) and two Carmichael numbers (1105 and 1729). |

### Cryptography

| Notebook | What it does |
|---|---|
| `Affine_Cipher.ipynb` | Encryption with the affine cipher, c = (a·p + b) mod 26, with a short explanation. |
| `The_RSA_Crypto_System.ipynb` | RSA encryption of two message blocks, c = mᵉ mod n. |
| `Substitution_Permutation_Networks.ipynb` | Encryption with a small substitution-permutation network, printing the state after every step. The example is from Stinson and Paterson, *Cryptography: Theory and Practice* (4th edition). |
| `Cryptography_Differential_Cryptoanalysis.ipynb` | First attempt at a differential attack on CipherTwo, a toy block cipher from the lecture with 4-bit blocks and three round keys. Not finished. |
| `Cryptography_Differential_Cryptoanalysis_CipherTWO.ipynb` | The finished version with comments. It recovers the three round keys one after the other from six pairs of plaintext and ciphertext. |
| `Brute_Force_Key_Finder.ipynb` | A piece of the CipherTwo attack (search for the first round key). It uses variables from the notebook above and does not run on its own. |
| `Generic_Preimage_Attack_Success.ipynb` | Uses SymPy to compute the limit of 1 − (1 − 2⁻ⁿ)^(2ⁿ) for n → ∞. This is the chance that a generic preimage attack with 2ⁿ tries succeeds (1 − 1/e, about 0.63). |

## What you need to run it

- Python 3 with Jupyter, or Google Colab. Most notebooks have an "Open in Colab" button at the top.
- No data files are needed.
- Only the Python standard library is used, apart from SymPy in `Generic_Preimage_Attack_Success.ipynb`.
- Several notebooks ask for their numbers with `input()` when you run them.

## Status

This is coursework. The code was written to understand the algorithms, so it is simple and not optimised, and it is not meant for real use (for example, the RSA notebook has no padding and uses small numbers). The repository is finished and not maintained.
