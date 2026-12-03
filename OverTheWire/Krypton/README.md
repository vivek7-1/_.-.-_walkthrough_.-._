Level 0 → Level 1
Getting the Password
The password is provided in Base64 format. Base64 is an encoding method, not encryption, so we don't need any key to retrieve the original text. We can simply decode it using a command in the terminal.
### Level 0 → Level 1

**Command used:**

```bash
echo "S1JZUFRPTklTR1JFQVQ=" | base64 -d
```

**Output:**

```text
KRYPTONISGREAT
```

Level 1 → Level 2
After logging in, I checked the contents of the krypton2 file using the cat command. The output looked like random characters, so I needed to identify the cipher used to transform the original message.
After examining the challenge, I used the ROT13 technique to decode the text.
 ## Level 1 → Level 2

### Understanding ROT13

After logging in, I checked the contents of the `krypton2` file using the `cat` command. The output looked like random characters, so I needed to identify the cipher used to transform the original message.

**Step 1: View the encrypted text**

```bash
cat krypton2
```

**Output:**

```text
YRIRY GJB CNFFJBEQ EBGGRA
```

**Step 2: Decrypt using ROT13**

After examining the challenge, I used the ROT13 technique to decode the text.

```bash
cat krypton2 | tr 'A-Za-z' 'N-ZA-Mn-za-m'
```

**Output:**

```text
LEVEL TWO PASSWORD ROTTEN
```

### Explanation

The `tr` command translates characters from one set to another.

Here, `A-Za-z` represents all uppercase and lowercase English letters, while `N-ZA-Mn-za-m` represents the corresponding letters shifted by 13 positions.

ROT13 is a substitution cipher in which each letter is replaced by the letter 13 positions ahead. The same process can be used for both encryption and decryption.

**What I learned:**

- How to identify ROT13-encrypted text.
- How to use the Linux `tr` command for decryption.
- ROT13 shifts each alphabetic character by 13 positions.

**Password for Level 2:**

```text
ROTTEN
```
Command used:
cat krypton2 | tr 'A-Za-z' 'N-ZA-Mn-za-m'
The tr command translates characters from one set to another. Here, it shifts each alphabetic character by 13 positions, reversing the ROT13 transformation.
After running the command, the encrypted text was converted into readable text, revealing the Level 2 password.
What I learned: ROT13 is a substitution cipher in which each letter is replaced by the letter 13 positions ahead. The same process can be used to encrypt and decrypt the message.
In level 2 use only ROTTEN not the entire keyword

Level 2 → Level 3
In this level, I was introduced to the Caesar cipher, a type of substitution cipher where each letter is shifted by a fixed number of positions in the alphabet.
Unlike the previous challenge, the encryption key is not provided directly. However, the challenge provides an encrypt program that allows us to encrypt our own text using the same key.
The interesting part of this challenge is that instead of trying different shifts manually, we can use the provided program to discover the substitution pattern.
 
Follow the instructions: 
 
We use command (ln) to link the file from another directory to current current directory and use it.
And one another thing we use /krypton/krypton2/encrypt /etc/issue but we use our own text file to find the pattern.
 
When I use /krypton/krypton2/encrypt ptext it gives a ciphertext and yupppp!  I found the pattern .
Level 3 → Level 4
In this level I found some files name found1,found2,found3
 
 
This hint introduces Frequency Analysis as the technique needed to approach the challenge.
Frequency Analysis is a cryptanalysis technique used to examine how often characters appear in an encrypted message.
In English, certain letters occur more frequently than others. For example, letters such as E, T, A, and O are commonly found in English text.
Here for analysis I use a github repo by Mike Rosinsky Krypton_Scripts/freq_analysis.py at master · m-rosinsky/Krypton_Scripts 
Here I the full process how to put that on working krypton directory.
First make a temporary directory 
 
Make file using touch and go inside the empty file using nano and paste the code using .py and use this command 
 
And use the previous file path where you want to copy 
 
And that you found the file use it in all the found1,found2,found3 file and  see the trends of letters
 
And use all the guessing game with letters you found the key 
 
And the key is BRUTE
Level 4 → Level 5
If you don’t understand the level here it is
In this level, the challenge introduces a different type of substitution cipher called the Vigenère Cipher.
Example of Vigenère Encryption
Let's take the example provided in the challenge:
•	Plaintext: PROCEED
•	Key: GOLDGOL
The key is repeated to match the length of the plaintext
This is the formula

C = (P + K) mod 26
Where:
•	C represents the ciphertext.
•	P represents the numerical value of the plaintext letter.
•	K represents the numerical value of the key letter.
•	mod 26 ensures that the result stays within the range of 0–25.(because alphabet has 26 letters)
For example, let's encrypt the first two letters:
First letter:
•	P = 15
•	G = 6
•	15 + 6 = 21
•	21 represents V.
Second letter:
•	R = 17
•	O = 14
•	17 + 14 = 31
•	31 mod 26 = 5
•	5 represents F.
Following the same process for the remaining letters produces the ciphertext.
In this level we use again the github repo which I copy on above level and make the same process to transfer the file.
 
I this screenshort I transfer all the file and run it on the found1 file with the keylength 6 as describe in in this level and with shift 0  
As you can see this is the output YIYWNQRLYTRHYDJTWZSLNNHTMJJYFNYIJJSLWNMFXBBKXIMJTBMIYJJNTYBWKWWLFGWISJSZYSYPJNFJQFWTYWKJJMMNSYWKYSAYMTSQZJRFDMKXFJJPKFSTTTJMBMJDSQIJPFJTSJWJPJIKXISJFFYXMQMYIMZYFSJWJNTWGJYGZTMTYSFFJTWJQBSFSJSJIJJNKWSXZYZKXMSSIFTXSSKTJTYWMYKLTISNJFITWIXNBSJHJF
So we use frequency analysis and found each character to most used and compare with the officialy trend letter which is (E) 
So we go again and again and found the key
 
So the key is FREKEY and use the other repo name vignere_decoder.py  to decrypt the kryptron6 
 
The key to the next level is CLEARTEXT 
Level 5 → Level 6
 
Here you can see the README in this level we don’t have key length and we have to find it.
So we use again the github repo program for key length.
 
In this program you find the percentage of being a key length or higher the percentage higher the chances of key length and not choose the first three.
So in previous level we have a key length 6 so we choose 9 in level if we don’t find anything then we go to the key length 6
 
Here we do the same thing as a previous level and find the key .
 
And use all the shift and combinations we found the key (KEYLENGTH).
 
And here we found the key RANDOM
Level 6 → Level 7
Read all the level 7  README section and back to work 
 
And here we make a file name a.txt to see how the cipher works 
 
And use this to link the dat file for encrypt6 
 
 
And use chmod to give permission
And when you open the cipher file it gives you the pattern and you have to resolve it.
EICTDGYIYZKTHNSIRFXYCPFUEOCKRNEICTDGYIYZKTHNSIRFXYCPFUEOCKRNEICTDGYIYZKTHNSIRFXYCPFUEOCKRNEICTDGYIYZKTHNSIRFXYCPFUEOCKRNEICTDGYIYZKTHNSIRFXYCPFUEOCKRNEICTDGYIYZKTHNSIRFXYCPFUEOCKRNEICTDGYIYZKTHNSIRFXYCPFUEOCKRNEICTDGYIYZK 
 
And if you see we found the pattern! 

 
Using the vignere_decoder.py we can get the final level key
 
And here it is we solve all the levels.
