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
 ## Level 2 → Level 3

### Understanding the Caesar Cipher

In this level, I was introduced to the Caesar cipher, a type of substitution cipher where each letter is shifted by a fixed number of positions in the alphabet.

Unlike the previous level, the encryption key is not provided directly. The challenge provides an `encrypt` program that allows us to encrypt our own text using the same key.

**Step 1: Navigate to the Krypton 2 directory**

```bash
cd /krypton/krypton2
```

**Step 2: List the available files**

```bash
ls
```

**Output:**

```text
README
encrypt
keyfile.dat
krypton3
```

The directory contains an `encrypt` program, a `keyfile.dat` file and the encrypted message stored in `krypton3`.

**Step 3: Read the encrypted message**

```bash
cat krypton3
```

**Output:**

```text
OMQEMDUEQMEK
```
Follow the instructions: 

**Step 4: Create a temporary directory**

```bash
mktemp -d
```

**Output:**

```text
/tmp/tmp.Wf2OnCpCDQ
```

The `mktemp -d` command creates a temporary directory with a unique name. I used this directory to perform the encryption process.

**Step 5: Navigate to the temporary directory**

```bash
cd /tmp/tmp.Wf2OnCpCDQ
```

**Step 6: Create a symbolic link to the key file**

```bash
ln -s /krypton/krypton2/keyfile.dat
```

This creates a symbolic link to `keyfile.dat` inside the temporary directory. This allows the encryption program to access the key file from the current working directory.

**Step 7: Check the directory contents**

```bash
ls
```

**Output:**

```text
keyfile.dat
```

**Step 8: Change directory permissions**

```bash
chmod 777 .
```

The `chmod 777 .` command gives read, write and execute permissions to the owner, group and others for the current directory.

**Step 9: Run the encryption program**

```bash
/krypton/krypton2/encrypt /etc/issue
```

Here, `/etc/issue` is supplied as the input file to the encryption program.

**Step 10: Check the generated files**

```bash
ls
```

**Output:**

```text
ciphertext  keyfile.dat
```

The encryption program generated a new file named `ciphertext`, which contains the encrypted content. The `keyfile.dat` symbolic link is also present in the directory.

 
We use command (ln) to link the file from another directory to current current directory and use it.
And one another thing we use /krypton/krypton2/encrypt /etc/issue but we use our own text file to find the pattern.

 ### Step 11: Create a plaintext file

First, I created a new file named `ptext` inside the temporary directory.

```bash
touch ptext
```

Next, I opened the file using Nano:

```bash
nano ptext
```

I entered the complete English alphabet into the file:

```text
ABCDEFGHIJKLMNOPQRSTUVWXYZ
```

**Note:** Nano displayed a warning that it could not create its history directory. However, I was still able to edit and save the file.

### Step 12: Verify the plaintext file

After saving the file, I checked its contents using `cat`.

```bash
cat ptext
```

**Output:**

```text
ABCDEFGHIJKLMNOPQRSTUVWXYZ
```

### Step 13: Encrypt the plaintext

Now I used the provided encryption program to encrypt the alphabet.

```bash
/krypton/krypton2/encrypt ptext
```

After running the command, I checked the directory contents:

```bash
ls
```

**Output:**

```text
ciphertext  keyfile.dat  ptext
```

The encryption program generated a new file named `ciphertext`.

### Step 14: Examine the encrypted alphabet

I viewed the contents of the generated ciphertext file:

```bash
cat ciphertext
```

**Output:**

```text
MNOPQRSTUVWXYZABCDEFGHIJKL
```

By comparing the original alphabet with the encrypted alphabet, I could identify the substitution pattern.

| Original alphabet | Encrypted alphabet |
|---|---|
| ABCDEFGHIJKLMNOPQRSTUVWXYZ | MNOPQRSTUVWXYZABCDEFGHIJKL |

Each letter has been shifted 12 positions forward.

### Step 15: Read the actual challenge ciphertext

Next, I checked the encrypted message provided in the `krypton3` file:

```bash
cat /krypton/krypton2/krypton3
```

**Output:**

```text
OMQEMDUEQMEK
```

### Step 16: Decrypt the message using tr

After identifying the substitution pattern, I used the Linux `tr` command to replace the encrypted alphabet with the original alphabet.

```bash
cat /krypton/krypton2/krypton3 | tr 'MNOPQRSTUVWXYZABCDEFGHIJKL' 'A-Z'
```

**Output:**

```text
CAESARISEASY
```

The decrypted message reveals the password for the next level.

**Password for Level 3:**

```text
CAESARISEASY
```
When I use /krypton/krypton2/encrypt ptext it gives a ciphertext and yupppp!  I found the pattern .

Level 3 → Level 4
In this level I found some files name found1,found2,found3
 
---

## Level 3 → Level 4

### Exploring the Krypton 3 Directory

After successfully solving the Caesar cipher challenge, I logged into the next level and navigated to the `/krypton/krypton3` directory to explore the available files.

**Step 1: Navigate to the Krypton 3 directory**

```bash
cd /krypton/krypton3
```

**Step 2: List the available files**

```bash
ls
```

**Output:**

```text
HINT1  HINT2  README  found1  found2  found3  krypton4
```
The next step is to examine the README and hint files to understand the encryption technique used in this level.

This hint introduces Frequency Analysis as the technique needed to approach the challenge.
Frequency Analysis is a cryptanalysis technique used to examine how often characters appear in an encrypted message.

In English, certain letters occur more frequently than others. For example, letters such as E, T, A, and O are commonly found in English text.

Here for analysis I use a github repo by Mike Rosinsky Krypton_Scripts/freq_analysis.py at master · m-rosinsky/Krypton_Scripts 

Here I the full process how to put that on working krypton directory.

First make a temporary directory 
 ### Creating a Temporary Directory

**Step 1: Create a temporary directory**

```bash
mktemp -d
```

**Output:**

```text
/tmp/tmp.4nCFVxJFr4
```

**Step 2: Navigate to the temporary directory**

```bash
cd /tmp/tmp.4nCFVxJFr4
```
Make file using touch and go inside the empty file using nano and paste the code using .py and use this command 
### Transferring the Python Script

I used SCP to transfer `file_analysis.py` from my Kali machine to the remote Krypton server.

**Command used:**

```bash
scp -P 2231 file_analysis.py krypton3@krypton.labs.overthewire.org:/tmp/tmp.DQAW41CRzm
```

After entering the password, the file was successfully transferred to the remote temporary directory.

**Transfer result:**

```text
file_analysis.py    100%    930    4.7KB/s    00:00
```
And use the previous file path where you want to copy 
 
And that you found the file use it in all the found1,found2,found3 file and  see the trends of letters
### Examining the Ciphertext

**Step 1: Copy the encrypted file**

I copied the `krypton4` file from the Krypton 3 directory into my temporary working directory.

```bash
cp /krypton/krypton3/krypton4 ./
```

**Step 2: Verify the file**

```bash
ls
```

**Output:**

```text
file_analysis.py  krypton4
```

**Step 3: Read the encrypted message**

```bash
cat krypton4
```

**Output:**

```text
KSVW BGSJD SVSIS VXBMI YQUK BNWCU ANMJS
```

### Performing Frequency Analysis

To understand the encryption pattern, I used the `file_analysis.py` script on the `found1` file.

```bash
python3 file_analysis.py /krypton/krypton3/found1 1
```

**Output:**

```text
S: 155
C: 107
O: 106
J: 102
U: 99
B: 87
G: 81
N: 74
D: 69
Z: 57
V: 56
W: 47
Y: 42
T: 32
X: 29
M: 29
L: 27
K: 25
A: 20
E: 17
F: 11
```

The output shows how frequently each character appears in the encrypted text. This information will help identify possible letter substitutions.

And use all the guessing game with letters you found the key 
### Applying Substitution Mapping

Based on the frequency analysis, I started testing possible letter substitutions using the Linux `tr` command.

**Step 1: Test the initial letter substitutions**

```bash
cat krypton4 | tr 'JDS' 'THE'
```

The `tr` command replaces each character in the first set with its corresponding character in the second set.

**Step 2: Gradually expand the substitutions**

As I identified more possible letter mappings, I expanded the substitution sets and checked the output after each attempt.

```bash
cat krypton4 | tr 'JDSQBK...' 'THEAOWL...'
```

**Intermediate output:**

```text
WELLD ONETH ELEVE LXOUR PASSW ORDIS ARUTE
```

The output was becoming more readable, revealing parts of the original message. However, some letters were still incorrect, so the substitution mapping needed further refinement.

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
---

## Level 4 → Level 5

### Preparing for Vigenère Cipher Analysis

**Step 1: Navigate to the Krypton 4 directory**

```bash
cd /krypton/krypton4
```

**Step 2: List the available files**

```bash
ls
```

**Output:**

```text
HINT  README  found1  found2  krypton5
```

**Step 3: Create a temporary directory**

```bash
mktemp -d
```

**Step 4: Navigate to the temporary directory**

```bash
cd /tmp/tmp.GME0x79MUx
```

**Step 5: Check the available Python scripts**

```bash
ls
```

**Output:**

```text
file_analysis.py  vigenere_decoder.py  vigenere_shift.py
```

### Applying Vigenère Shift

**Step 6: Generate the shifted ciphertext**

The `vigenere_shift.py` script takes the encrypted file, key length and shift value as arguments.

```bash
python3 vigenere_shift.py /krypton/krypton4/found1 6 0 > shift1
```

The output is redirected into a file named `shift1`.

**Step 7: Perform frequency analysis**

I used the `file_analysis.py` script to examine the character frequencies in the generated file.

```bash
python3 file_analysis.py shift1 1
```

**Output:**

```text
J: 37
S: 24
Y: 22
T: 20
W: 17
F: 17
M: 16
I: 14
N: 12
K: 11
X: 9
Z: 7
B: 7
Q: 6
L: 5
P: 4
R: 3
H: 3
D: 3
G: 3
A: 1
```

**Step 8: Generate another shifted ciphertext**

Next, I changed the shift value from `0` to `1` and saved the result in another file named `shift2`.

```bash
python3 vigenere_shift.py /krypton/krypton4/found1 6 1 > shift2
```

**Step 9: Analyse the new ciphertext**

```bash
python3 file_analysis.py shift2 1
```

**Output:**

```text
V: 35
K: 31
Y: 19
F: 19
Z: 18
U: 16
R: 16
J: 14
I: 12
E: 12
N: 8
W: 7
C: 7
P: 7
T: 6
X: 4
M: 3
S: 2
G: 2
```

By changing the shift value and comparing the frequency distributions, I began analysing the ciphertext to identify the Vigenère encryption pattern.

I this screenshort I transfer all the file and run it on the found1 file with the keylength 6 as describe in in this level and with shift 0  

As you can see this is the output 

YIYWNQRLYTRHYDJTWZSLNNHTMJJYFNYIJJSLWNMFXBBKXIMJTBMIYJJNTYBWKWWLFGWISJSZYSYPJNFJQFWTYWKJJMMNSYWKYSAYMTSQZJRFDMKXFJJPKFSTTTJMBMJDSQIJPFJTSJWJPJIKXISJFFYXMQMYIMZYFSJWJNTWGJYGZTMTYSFFJTWJQBSFSJSJIJJNKWSXZYZKXMSSIFTXSSKTJTYWMYKLTISNJFITWIXNBSJHJF

So we use frequency analysis and found each character to most used and compare with the officialy trend letter which is (E) 

So we go again and again and found the key
### Calculating the Vigenère Key

After performing frequency analysis, I compared the most frequently occurring ciphertext letters with the expected English letter `E`.

I used the alphabet position method to calculate the key characters.

**Alphabet reference:**

```text
ABCDEFGHIJKLMNOPQRSTUVWXYZ
01234567890123456789012345
```

**Key calculations:**

```text
J - E = F
V - E = R
I - E = E
O - E = K
I - E = E
C - E = Y
```

By repeating this process, I obtained the Vigenère key:

```text
FREKEY
```
So the key is FREKEY and use the other repo name vignere_decoder.py  to decrypt the kryptron6 
### Decrypting the Message

After identifying the Vigenère key `FREKEY`, I used the `vigenere_decoder.py` script to decrypt the next level's message.

**Step 1: View the encrypted message**

```bash
cat /krypton/krypton4/krypton5
```

**Output:**

```text
HCIKV RJOX
```

**Step 2: Decrypt using the Vigenère key**

```bash
python3 vigenere_decoder.py /krypton/krypton4/krypton5 FREKEY
```

**Output:**

```text
Decoding file '/krypton/krypton4/krypton5' with key 'FREKEY':

CLEARTEXT
```

The decryption was successful. The Vigenère key `FREKEY` revealed the password for the next level.

**Password for Level 5:**

```text
CLEARTEXT
```
The key to the next level is CLEARTEXT 

Level 5 → Level 6
 
Here you can see the README in this level we don’t have key length and we have to find it.
So we use again the github repo program for key length.
---

## Level 5 → Level 6

### Finding the Vigenère Key Length

**Step 1: Create a temporary directory**

```bash
mktemp -d
```

**Output:**

```text
/tmp/tmp.VJoiy26ilu
```

**Step 2: Navigate to the temporary directory**

```bash
cd /tmp/tmp.VJoiy26ilu
```

**Step 3: List the available Python scripts**

```bash
ls
```

**Output:**

```text
file_analysis.py  keylength.py  vigenere_decoder.py  vigenere_shift.py
```

**Step 4: Analyse the first ciphertext file**

I used `keylength.py` to calculate the possible Vigenère key lengths by analysing the ciphertext in `found1`.

```bash
python3 keylength.py /krypton/krypton5/found1
```

**Output:**

```text
Chance key length is:
1 = 14.82%
2 = 13.64%
3 = 12.92%
4 = 6.12%
5 = 2.04%
6 = 12.92%
7 = 1.96%
8 = 2.6%
9 = 9.03%
10 = 1.82%
11 = 1.01%
12 = 5.84%
13 = 0.87%
14 = 1.68%
15 = 1.73%
16 = 0.89%
17 = 0.42%
18 = 9.03%
19 = 0.67%
```

**Step 5: Analyse the second ciphertext file**

```bash
python3 keylength.py /krypton/krypton5/found2
```

**Output:**

```text
Chance key length is:
1 = 14.96%
2 = 13.22%
3 = 12.34%
4 = 5.99%
5 = 2.15%
6 = 12.34%
7 = 2.1%
8 = 3.06%
9 = 8.5%
10 = 1.74%
11 = 1.66%
12 = 5.47%
13 = 1.52%
14 = 1.96%
15 = 1.57%
16 = 1.44%
17 = 0.69%
18 = 8.5%
19 = 0.77%
```

**Step 6: Analyse the third ciphertext file**

```bash
python3 keylength.py /krypton/krypton5/found3
```
In this program you find the percentage of being a key length or higher the percentage higher the chances of key length and not choose the first three.
So in previous level we have a key length 6 so we choose 9 in level if we don’t find anything then we go to the key length 6
### Performing Frequency Analysis on the Ciphertext

After analysing the possible key lengths, I used `vigenere_shift.py` to separate and examine the ciphertext.

**Step 7: Analyse the first ciphertext file**

```bash
python3 vigenere_shift.py /krypton/krypton5/found1 9 0 > shift0
```

I saved the shifted output in a file named `shift0`.

Next, I performed frequency analysis:

```bash
python3 file_analysis.py shift0 1
```

**Output:**

```text
B: 19
O: 17
C: 17
R: 12
D: 12
X: 12
K: 11
S: 9
Y: 8
P: 7
N: 6
V: 5
Q: 5
G: 4
M: 4
W: 3
F: 3
Z: 3
L: 2
I: 2
A: 1
E: 1
U: 1
```

**Step 8: Analyse the second ciphertext file**

```bash
python3 vigenere_shift.py /krypton/krypton5/found2 9 0 > shift1
```

Then I checked the character frequencies:

```bash
python3 file_analysis.py shift1 1
```

**Output:**

```text
O: 24
Y: 22
K: 20
D: 18
S: 12
R: 9
X: 9
C: 8
B: 7
V: 6
M: 6
N: 5
Q: 5
G: 4
P: 4
E: 4
W: 4
L: 4
I: 2
F: 2
Z: 1
A: 1
```

**Step 9: Analyse the third ciphertext file**

```bash
python3 vigenere_shift.py /krypton/krypton5/found3 9 0 > shift2
```

Then I performed frequency analysis:

```bash
python3 file_analysis.py shift2 1
```

**Output (visible portion):**

```text
C: 24
O: 22
K: 18
D: 18
Y: 16
```
Here we do the same thing as a previous level and find the key .
### Calculating the Vigenère Key

To identify the key characters, I compared the ciphertext letters with the most common English letter `E`.

I used the following alphabet positions:

```text
ABCDEFGHIJKLMNOPQRSTUVWXYZ
01234567890123456789012345
```

**Key calculations:**

```text
O - E = K
I - E = E
C - E = Y
```

The calculations revealed the first three key characters:

```text
KEY
```
And use all the shift and combinations we found the key (KEYLENGTH).

I used the Python Vigenère decoder to decrypt the encrypted file using the key `KEYLENGTH`.

```bash
python3 vigenere_decoder.py /krypton/krypton5/krypton6 KEYLENGTH
```

**Output:**

```text
Decoding file '/krypton/krypton5/krypton6' with key 'KEYLENGTH':

RANDOM
```
And here we found the key RANDOM
Level 6 → Level 7
Read all the level 7  README section and back to work 
### Step 1: Navigate to the Krypton 6 directory

First, I navigated to the Krypton 6 directory.

```bash
cd /krypton/krypton6
```

### Step 2: List the available files

I used the `ls` command to view all the available files in the directory.

```bash
ls
```

**Output:**

```text
HINT1  HINT2  README  encrypt6  keyfile.dat  krypton7  onetime
```

### Step 3: Read the first hint

Next, I examined the first hint to understand the encryption technique used in this level.

```bash
cat HINT1
```

**Output:**

```text
The 'random' generator has a limited number of bits, and is periodic.
Entropy analysis and a good look at the bytes in a hex editor will help.

There is a pattern!
```

### Step 4: Read the second hint

I then checked the second hint for additional information about the encryption method.

```bash
cat HINT2
```

**Output:**

```text
8 bit LFSR
``` 
And here we make a file name a.txt to see how the cipher works 
 
And use this to link the dat file for encrypt6 
### Step 5: Create a Temporary Working Directory

First, I created a temporary directory to work with the encryption files.

```bash
mktemp -d
```

**Output:**

```text
/tmp/tmp.HjtoWKOoga
```

### Step 6: Navigate to the Temporary Directory

I moved into the newly created directory.

```bash
cd /tmp/tmp.HjtoWKOoga
```

### Step 7: Check the Available Files

I used `ls` to check the files available in the directory.

```bash
ls
```

**Output:**

```text
vignere_decoder.py
```

### Step 8: Create and Edit a Text File

I created a new text file named `a.txt` and opened it using Nano.

```bash
touch a.txt
nano a.txt
```

**Output:**

```text
Unable to create directory /home/krypton6/.local/share/nano/: No such file or directory
It is required for saving/loading search history or cursor positions.
```

### Step 9: Attempt to Execute the Encryption Program

First, I attempted to execute the following command:

```bash
/krypton/krypton6/encrypt6a.txt cipher_a.txt
```

**Output:**

```text
-bash: /krypton/krypton6/encrypt6a.txt: No such file or directory
```

Then, I tried running the encryption program with the input and output filenames:

```bash
/krypton/krypton6/encrypt6 a.txt cipher_a.txt
```

**Output:**

```text
failed to open keyfile
```

### Step 10: Examine the Contents of a.txt

Finally, I used the `cat` command to inspect the contents of the text file.

```bash
cat a.txt
```

**Output (visible portion):**

```text
AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA...
AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA...
```
And use chmod to give permission
And when you open the cipher file it gives you the pattern and you have to resolve it.
EICTDGYIYZKTHNSIRFXYCPFUEOCKRNEICTDGYIYZKTHNSIRFXYCPFUEOCKRNEICTDGYIYZKTHNSIRFXYCPFUEOCKRNEICTDGYIYZKTHNSIRFXYCPFUEOCKRNEICTDGYIYZKTHNSIRFXYCPFUEOCKRNEICTDGYIYZKTHNSIRFXYCPFUEOCKRNEICTDGYIYZKTHNSIRFXYCPFUEOCKRNEICTDGYIYZK 
 
And if you see we found the pattern! 

 
Using the vignere_decoder.py we can get the final level key
 
And here it is we solve all the levels.
