By using Cryptography, we can ensure authenticity, integrity and confidentiality in our communications.

It's 21:36, 6.11.26 right now.
I have no brain fuel left for a 23 minute video and actually absorbing any knowledge. Imma head to bed. See ya tomorrow!
7.11.26 8:15

Symmetrical encryption:
Message -> Key = Cypher
Cypher -> Key = Message

But if we can deliver the key, can't we just deliver the message?

Encryption properties:
Confusion: Each bit in the cypher text depends on several parts of the key.

Diffusion: One small change in the plaintext produces a big change in the cypher text.

I've seen EBC and CBC. 
Performance vs Security.

CTR is the best of both worlds.

##### XOR
```
hacker@cryptography~xor:~/Intro_To_Cybersecurity/Cryptography$ cat /challenge/run 
#!/usr/bin/exec-suid -- /usr/bin/python3 -I

import random
import sys

key = random.randrange(1, 256)
plain_secret = random.randrange(0, 256)
cipher_secret = plain_secret ^ key

print(f"The key: {key}")
print(f"Encrypted secret: {cipher_secret}")
if int(input("Decrypted secret? ")) == plain_secret:
    print("CORRECT! Your flag:")
    print(open("/flag").read())
else:
    print("INCORRECT!")
    sys.exit(1)
```

```
  

key = 152

cypher_text = 135

  

decrypted_text = cypher_text^key

  

print(decrypted_text)
```

##### XORing Hex
```
hacker@cryptography~xoring-hex:~/Intro_To_Cybersecurity/Cryptography$ cat /challenge/run 
#!/usr/bin/exec-suid -- /usr/bin/python3 -I

import random
import sys

for n in range(10):
    print(f"Challenge number {n}...")

    key = random.randrange(1, 256)
    plain_secret = random.randrange(0, 256)
    cipher_secret = plain_secret ^ key

    print(f"The key: {key:#04x}")
    print(f"Encrypted secret: {cipher_secret:#04x}")
    answer = int(input("Decrypted secret? "), 16)
    print(f"You entered: {answer:#04x}, decimal {answer}.")
    if answer != plain_secret:
        print("INCORRECT!")
        sys.exit(1)

    print("Correct! Moving on.")

print("CORRECT! Your flag:")
print(open("/flag").read())
```
At some point i'll automate it.

```
#!/usr/bin/env python3

from pwn import *

  

io = process('/challenge/run')

  

i = 0

  

while (i < 10):

    io.recvuntil(b"The key: ")

    key = io.recvline().strip().decode()

    key = int(key, 16)

    io.recvuntil(b"Encrypted secret: ")

    cypher = io.recvline().strip().decode()

    cypher = int(cypher, 16)

    plaintext = cypher ^ key

    plaintext = hex(plaintext)

    print("PLAINTEXT:")

    print(plaintext)

    io.recvuntil(b"Decrypted secret? ")

    io.sendline(plaintext.encode())

    i = i + 1

  

print(io.recvall().decode())
```
Yeah I used an LLM to make me the pwn script, but the XOR part I of course did myself.

##### XORing ASCII
So lets convert ASCII to hex and then convert the result back to ASCII!

```
hacker@cryptography~xoring-ascii:~/Intro_To_Cybersecurity/Cryptography$ cat /challenge/run 
#!/usr/bin/exec-suid -- /usr/bin/python3 -I

import random
import string
import sys

if not sys.stdin.isatty():
    print("You must interact with me directly. No scripting this!")
    sys.exit(1)

for n in range(1, 10):
    print(f"Challenge number {n}...")
    pt_chr, ct_chr = random.sample(
        string.digits + string.ascii_letters + string.punctuation,
        2
    )
    key = ord(pt_chr) ^ ord(ct_chr)

    print(f"- Encrypted Character: {ct_chr}")
    print(f"- XOR Key: {key:#04x}")
    answer = input("- Decrypted Character? ").strip()
    if answer != pt_chr:
        print("Incorrect!")
        sys.exit(1)

    print("Correct! Moving on.")

print("You have mastered XORing ASCII! Your flag:")
print(open("/flag").read())
```

```
from pwn import *

  

io = process('/challenge/run', stdin=PTY, stdout=PTY)

  

for i in range(1, 10):

    io.recvuntil(b"- Encrypted Character: ")

    # Read the raw character bytes and decode them into a python string

    cypher_char = io.recvline().strip().decode('ascii')

  

    io.recvuntil(b"- XOR Key: ")

    key_raw = io.recvline().strip()

  

    # Convert the character to its ASCII integer value using ord()

    cypher_int = ord(cypher_char)

    # Convert the hex key (e.g. '0x41') to an integer

    key_int = int(key_raw, 16)

    # XOR the two integers together

    plaintext_int = cypher_int ^ key_int

    # Convert the resulting integer back to a character

    plaintext_char = chr(plaintext_int)

    io.recvuntil(b"- Decrypted Character? ")

    # Encode the answer character back to bytes before sending

    io.sendline(plaintext_char.encode('ascii'))

  

# Clean up and print the remaining output containing your flag

print(io.recvall().decode('ascii'))
```

##### XORing ASCII Strings
```
hacker@cryptography~xoring-ascii-strings:~/Intro_To_Cybersecurity/Cryptography$ cat /challenge/run 
#!/usr/bin/exec-suid -- /usr/bin/python3 -I

import random
import string
import sys

from Crypto.Util.strxor import strxor

valid_keys = "!#$%&()"
valid_chars = ''.join(
    c for c in string.ascii_letters
    if all(chr(ord(k)^ord(c)) in string.ascii_letters for k in valid_keys)
)

print(valid_keys, valid_chars)

for n in range(1, 10):
    print(f"Challenge number {n}...")

    key_str = ''.join(random.sample(valid_keys*10, 10))
    pt_str = ''.join(random.sample(valid_chars*10, 10))
    ct_str = strxor(pt_str.encode(), key_str.encode()).decode()

    print(f"- Encrypted String: {ct_str}")
    print(f"- XOR Key String: {key_str}")
    answer = input("- Decrypted String? ").strip()
    if answer != pt_str:
        print("Incorrect!")
        sys.exit(1)

    print("Correct! Moving on.")

print("You have mastered XORing ASCII! Your flag:")
print(open("/flag").read())
```

```
from Crypto.Util.strxor import strxor

from pwn import *

  

io = process('/challenge/run', stdin=PTY, stdout=PTY)

  

for i in range(1, 10):

    io.recvuntil(b"- Encrypted String: ")

    cypher_str = io.recvline().strip() # Bytes

  

    io.recvuntil(b"- XOR Key String: ")

    key_raw = io.recvline().strip() # Bytes

    plaintext_bytes = strxor(cypher_str, key_raw) # XOR Bytes String

    plaintext_str = plaintext_bytes.decode("utf-8") # Bytes to String

    io.recvuntil(b"- Decrypted String? ")

    io.sendline(plaintext_str) # Send Da String

  

print(io.recvall().decode('ascii'))
```

##### OTP
```
hacker@cryptography~one-time-pad:~/Intro_To_Cybersecurity/Cryptography$allenge/run 
#!/usr/bin/exec-suid -- /usr/bin/python3 -I

from Crypto.Random import get_random_bytes
from Crypto.Util.strxor import strxor

flag = open("/flag", "rb").read()

key = get_random_bytes(len(flag))
ciphertext = strxor(flag, key)

print(f"One-Time Pad Key (hex): {key.hex()}")
print(f"Flag Ciphertext (hex): {ciphertext.hex()}")
```

```
hacker@cryptography~one-time-pad:~/Intro_To_Cybersecurity/Cryptography$ /challenge/run 
One-Time Pad Key (hex): 58a69a711b9069fcec086001fd0d34bd5a318f8259055b7f9f94d543cfacd5de24d2fb0bdef9859d1393b0c7cf56b2821782c8f666faa95ba56be3a0
Flag Ciphertext (hex): 28d1f45f78ff0590896f057aac4443db2e07f9c36e496b3ecda6ba068ccea1955da3cf44a7a0b5b342cb80a4b51bc8f544cffba722b49a1edf3c9eaa
```

Ok. So there is the key and the Chipher. Together I should be able to get the flag!.

```
from Crypto.Util.strxor import strxor

  

cypher_hex = '28d1f45f78ff0590896f057aac4443db2e07f9c36e496b3ecda6ba068ccea1955da3cf44a7a0b5b342cb80a4b51bc8f544cffba722b49a1edf3c9eaa'

key_hex = '58a69a711b9069fcec086001fd0d34bd5a318f8259055b7f9f94d543cfacd5de24d2fb0bdef9859d1393b0c7cf56b2821782c8f666faa95ba56be3a0'

  

cypher_bytes = bytes.fromhex(cypher_hex)

key_bytes = bytes.fromhex(key_hex)

  

flag_bytes = strxor(cypher_bytes, key_bytes)

flag = flag_bytes.decode("ascii")

print(flag)
```

```
from Crypto.Util.strxor import strxor

from pwn import *

  

io = process('/challenge/run', stdin=PTY, stdout=PTY)

  

io.recvuntil(b"One-Time Pad Key (hex): ")

key_hex = io.recvline().strip().decode()

  

io.recvuntil(b"Flag Ciphertext (hex): ")

cypher_hex = io.recvline().strip().decode()

  

key_bytes    = bytes.fromhex(key_hex)

cypher_bytes = bytes.fromhex(cypher_hex)

  

flag_bytes = strxor(cypher_bytes, key_bytes)

flag = flag_bytes.decode("ascii")

print(flag)
```

##### OTP Tampering
Dispatcher
```
hacker@cryptography~one-time-pad-tampering:~/Intro_To_Cybersecurity/Cryptography$ cat /challenge/dispatcher 
#!/usr/bin/exec-suid -- /usr/bin/python3 -I

from Crypto.Util.strxor import strxor

key = open("/challenge/.key", "rb").read()
ciphertext = strxor(b"sleep", key[:5])

print(f"TASK: {ciphertext.hex()}")
```

Worker:
```
hacker@cryptography~one-time-pad-tampering:~/Intro_To_Cybersecurity/Cryptography$ cat /challenge/worker
#!/usr/bin/exec-suid -- /usr/bin/python3 -I

from Crypto.Util.strxor import strxor

import time
import sys

key = open("/challenge/.key", "rb").read()

while line := sys.stdin.readline():
    if not line.startswith("TASK: "):
        continue
    data = bytes.fromhex(line.split()[1])
    cipher_len = min(len(data), len(key))
    plaintext = strxor(data[:cipher_len], key[:cipher_len])

    print(f"Hex of plaintext: {plaintext.hex()}")
    print(f"Received command: {plaintext}")
    if plaintext == b"sleep":
        print("Sleeping!")
        time.sleep(1)
    elif plaintext == b"flag!":
        print("Victory! Your flag:")
        print(open("/flag").read())
    else:
        print("Unknown command!")
```
So we need the command to end up as "flag!".
We need to find what input to pair with sleep to produce flag!.

```
from Crypto.Util.strxor import strxor

  

ciphertext = strxor(b"sleep", b"flag!")

  

ciphertext = ciphertext.decode("ascii")

  

print(ciphertext)
```
Value is "Q".

Let's test it.

It's not working. Lets think again.
 In the dispatcher code we XOR sleep from the value in the key.
 Then we take the hex value and XOR it against the key.

text XOR cipher = encryption

encryption XOR key = text
Ok I understand it now.

I can put "sleep" in the .key file.
THEN I do "sleep" XOR "flag!" = some bytes
Then the code does some bytes XOR sleep to get flag! again.
so:
Wait. I don't know the key....

If I run dispatcher it does
"sleep" XOR something = f00aed717f in hex

We can get the key if we do:
sleep XOR f00aed717f (to bytes) = key!

```
from Crypto.Util.strxor import strxor

  

plaintext = b"sleep"

cipher_hex = "f00aed717f"

cipher = bytes.fromhex(cipher_hex)

  

key = strxor(plaintext, cipher)

  

target_value = strxor(b"flag!", key)
```
Yes. Made an LLM put it in a pwn file because I can't be bothered with my current mood. Sorry for the TMI!
Logic by me. MEH.

##### Many Time Pad
8.11.26 17:00

```
hacker@cryptography~many-time-pad:~$ cat /challenge/run 
#!/usr/bin/exec-suid -- /usr/bin/python3 -I

from Crypto.Random import get_random_bytes
from Crypto.Util.strxor import strxor

flag = open("/flag", "rb").read()

key = get_random_bytes(256)
ciphertext = strxor(flag, key[:len(flag)])

print(f"Flag Ciphertext (hex): {ciphertext.hex()}")

while True:
    plaintext = bytes.fromhex(input("Plaintext (hex): "))
    ciphertext = strxor(plaintext, key[:len(plaintext)])
    print(f"Ciphertext (hex): {ciphertext.hex()}")
```
If I do flag XOR 000... with the flag length I should get the flag!
It's true, but I don't see how it works RN.
So am getting the result of flag XOR random data in hex.

{flag} XOR key = "db571c2023634050f10ed7623a8476bff1cff6c05c1827919733a7e29396e0680c15910317781b074a1d88998131a1f2490b87355811173f974a5ddb"

60 A, because cipher in hex is 120
AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA
in hex:
414141414141414141414141414141414141414141414141414141414141414141414141414141414141414141414141414141414141414141414141 XOR key = ea61334f014d6d7dd528f3582ebd4dabdcc6fcf77b100be9843f85eab9b5ed6a756381113b7235685a04f8bbba3d9ac45b07f5255d1e653bac5c6190
Wait. we can XOR 0.
303030303030303030303030303030303030303030303030303030303030303030303030303030303030303030303030303030303030303030303030 XOR key = key!

key in hex is 9b10423e703c1c0ca45982295fcc3cdaadb78d860a617a98f54ef49bc8c49c1b0412f0604a0344192b7589cacb4cebb52a7684542c6f144add2d10e1

so....

```
  

from Crypto.Util.strxor import strxor

  

flag_cipher = "db571c2023634050f10ed7623a8476bff1cff6c05c1827919733a7e29396e0680c15910317781b074a1d88998131a1f2490b87355811173f974a5ddb"

key = "9b10423e703c1c0ca45982295fcc3cdaadb78d860a617a98f54ef49bc8c49c1b0412f0604a0344192b7589cacb4cebb52a7684542c6f144add2d10e1"

  

flag_cipher_bytes = bytes.fromhex(flag_cipher)

key_bytes = bytes.fromhex(key)

  

flag_bytes = strxor(flag_cipher_bytes, key_bytes)

  

flag = flag_bytes.decode("utf-8")

  

print(flag)
```

This did not work.

```
from Crypto.Util.strxor import strxor

flag_cipher_hex = "30e67699a565872d91221ed6ce42393e0c8a418e7c4ac9e5df673a927115cb29eaf84cd6c3399f3fe349ab5afc56e1efbf4a3b027bbf0b6a4d7f873d"
zero_hex = "303030303030303030303030303030303030303030303030303030303030303030303030303030303030303030303030303030303030303030303030"
key_hex = "70a12887f63adb71c4754b9dab0a735b50f23ac82a3394ecbd1a69eb2a47b75ae2ff2db59e42c0218221aa09b62baba8dc3738630fc1081f0718ca07"

flag_cipher_bytes = bytes.fromhex(flag_cipher_hex)
key_bytes = bytes.fromhex(key_hex)
zero_bytes = bytes.fromhex(zero_hex)

flag_bytes = strxor(strxor(flag_cipher_bytes, key_bytes), zero_bytes)
print(flag_bytes.decode("utf-8"))
```

```
#!/usr/bin/env python3

from pwn import process, remote, context

  

context.log_level = "info"

  

# Local pwn.college challenge:

io = process("/challenge/run")

  

# If this were a remote service, use:

# io = remote("hostname", 1337)

  

# Read the encrypted flag

io.recvuntil(b"Flag Ciphertext (hex): ")

flag_ct_hex = io.recvline().strip().decode()

flag_ct = bytes.fromhex(flag_ct_hex)

  

# Send an all-zero plaintext of the same length.

# The oracle returns: ciphertext = plaintext XOR key = key

io.recvuntil(b"Plaintext (hex): ")

io.sendline(b"00" * len(flag_ct))

  

# Read the recovered key bytes

io.recvuntil(b"Ciphertext (hex): ")

key_hex = io.recvline().strip().decode()

key = bytes.fromhex(key_hex)

  

# flag = flag_ciphertext XOR key

flag = bytes(a ^ b for a, b in zip(flag_ct, key))

print(flag.decode())

  

io.close()
```
because:
```
Flag Ciphertext (hex): 30e67699a565872d91221ed6ce42393e0c8a418e7c4ac9e5df673a927115cb29eaf84cd6c3399f3fe349ab5afc56e1efbf4a3b027bbf0b6a4d7f873d
Plaintext (hex): 303030303030303030303030303030303030303030303030303030303030303030303030303030303030303030303030303030303030303030303030
Ciphertext (hex): 70a12887f63adb71c4754b9dab0a735b50f23ac82a3394ecbd1a69eb2a47b75ae2ff2db59e42c0218221aa09b62baba8dc3738630fc1081f0718ca07
```
I XOR against 0 to get the key, I need to XOR against 0 again to flip it back.
If I would have send 00 instead of 30 in hex I wouldn't have to do it twice. I had a misunderstanding.

##### AES
```
hacker@cryptography~aes:~/Intro_To_Cybersecurity/Cryptography$allenge/run 
#!/usr/bin/exec-suid -- /usr/bin/python3 -I

from Crypto.Cipher import AES
from Crypto.Util.Padding import pad
from Crypto.Random import get_random_bytes

flag = open("/flag", "rb").read()

key = get_random_bytes(16)
cipher = AES.new(key=key, mode=AES.MODE_ECB)
ciphertext = cipher.encrypt(pad(flag, cipher.block_size))

print(f"AES Key (hex): {key.hex()}")
print(f"Flag Ciphertext (hex): {ciphertext.hex()}")
```

```
hacker@cryptography~aes:~/Intro_To_Cybersecurity/Cryptography$ /challenge/run 
AES Key (hex): 6cbcf4b120502653364a9a72b626d6b2
Flag Ciphertext (hex): 031bbfcd878154f8e49a206ef320a4b22eadc57afbda35bc473157cd58c65ae4f26a3acd0cb91d10e3976f5fa60421ac3ec85b1afc5ae22b8cbe65c714b60e43
```

```
from Crypto.Cipher import AES

from Crypto.Util.Padding import unpad

  

def decrypt_aes_ecb_hex(ciphertext_hex, key_hex):

    ciphertext = bytes.fromhex(ciphertext_hex)

    key = bytes.fromhex(key_hex)

    cipher = AES.new(key, AES.MODE_ECB)

    padded_plaintext = cipher.decrypt(ciphertext)

    plaintext = unpad(padded_plaintext, AES.block_size)

    return plaintext.decode('utf-8')

  

key_hex = "6cbcf4b120502653364a9a72b626d6b2"

  

ciphertext_hex = "031bbfcd878154f8e49a206ef320a4b22eadc57afbda35bc473157cd58c65ae4f26a3acd0cb91d10e3976f5fa60421ac3ec85b1afc5ae22b8cbe65c714b60e43"

  

try:

    result = decrypt_aes_ecb_hex(ciphertext_hex, key_hex)

    print("TEXT: ", result)

except ValueError as e:

    print("DUMBASS: ", e)

except Exception as e:

    print("ERROR: ", e)
```

##### AES-ECB-CPA
```
hacker@cryptography~aes-ecb-cpa:~$ cat /challenge/run 
#!/usr/bin/exec-suid -- /usr/bin/python3 -I

from Crypto.Cipher import AES
from Crypto.Util.Padding import pad
from Crypto.Random import get_random_bytes

flag = open("/flag", "rb").read()

key = get_random_bytes(16)
cipher = AES.new(key=key, mode=AES.MODE_ECB)

while True:
    print("Choose an action?")
    print("1. Encrypt chosen plaintext.")
    print("2. Encrypt part of the flag.")
    if (choice := int(input("Choice? "))) == 1:
        pt = input("Data? ").strip().encode()
    elif choice == 2:
        index = int(input("Index? "))
        length = int(input("Length? "))
        pt = flag[index:index+length]
    else:
        break

    ct = cipher.encrypt(pad(pt, cipher.block_size))
    print(f"Result: {ct.hex()}")
```

```
hacker@cryptography~aes-ecb-cpa:~$ /challenge/run 
Choose an action?
1. Encrypt chosen plaintext.
2. Encrypt part of the flag.
Choice? 1
Data? p
Result: 1358c00b7799264cb0e16d7575abe742
Choose an action?
3. Encrypt chosen plaintext.
4. Encrypt part of the flag.
Choice? 2
Index? 0
Length? 1
Result: 1358c00b7799264cb0e16d7575abe742
Choose an action?
5. Encrypt chosen plaintext.
6. Encrypt part of the flag.
Choice? 1
Data? w
Result: cc642a37b7b9706d11c0e3bf75dd33f5
Choose an action?
7. Encrypt chosen plaintext.
8. Encrypt part of the flag.
Choice? 2
Index? 1
Length? 1
Result: cc642a37b7b9706d11c0e3bf75dd33f5
Choose an action?
9. Encrypt chosen plaintext.
10. Encrypt part of the flag.
Choice? 1
Data? n
Result: f187685c1c71bf765ee55d278b22b17c
Choose an action?
11. Encrypt chosen plaintext.
12. Encrypt part of the flag.
Choice? 2
Index? 2
Length? 1
Result: f187685c1c71bf765ee55d278b22b17c
Choose an action?
13. Encrypt chosen plaintext.
14. Encrypt part of the flag.
Choice? 
```

See where I am going with this?
EZ script with pwn tools if current cipher = flag index cipher:
save to some object
itterate with +1.
EZ.
Is it cheating letting AI do it? I did the logic, so IDK.
I will try by myself. Even though manual coding is inefficient now, it's still art.
Later.

```
#!/usr/bin/env python3
from pwn import *
import string

context.log_level = "error"

# Local pwn.college challenge
io = process("/challenge/run")

# If remote:
# io = remote("hostname", 1337)

def enc_chosen(data: bytes) -> str:
    io.recvuntil(b"Choice? ")
    io.sendline(b"1")
    io.recvuntil(b"Data? ")
    io.sendline(data)
    io.recvuntil(b"Result: ")
    return io.recvline().strip().decode()

def enc_flag(index: int, length: int = 1) -> str:
    io.recvuntil(b"Choice? ")
    io.sendline(b"2")
    io.recvuntil(b"Index? ")
    io.sendline(str(index).encode())
    io.recvuntil(b"Length? ")
    io.sendline(str(length).encode())
    io.recvuntil(b"Result: ")
    return io.recvline().strip().decode()

# Printable, non-whitespace characters. The service does input().strip(),
# so whitespace candidates would be stripped and break.
candidates = [c for c in string.printable if not c.isspace()]

# Build ciphertext -> character codebook.
codebook = {}
for c in candidates:
    ct = enc_chosen(c.encode())
    codebook[ct] = c

flag = ""
idx = 0

while True:
    ct = enc_flag(idx, 1)
    ch = codebook.get(ct)

    if ch is None:
        print(f"[!] No match at index {idx}: {ct}")
        break

    flag += ch
    print(f"[+] {idx}: {ch!r} -> {flag}")

    if ch == "}":
        break

    idx += 1

print(f"\nFlag: {flag}")
io.close()
```

Does writing the script via an LLM atrophy my mind? Or maybe if my focus is to learn and advance in the cybersecurity curriculum, learning and getting the logivc right should be the main point and doing the code by hand just takes time?

*"- **Offload freely:** API lookups, pwntools idioms, "what's the hex for X", debugging a stack trace, reviewing your finished script. These are reference material, the same as reading docs.*
    
- ***Never offload:** the attack strategy. "How do I break this?" is the challenge. If you ask that, you're not doing pwn.college, you're watching it.*
    
- ***Gray zone:** having the LLM write the first draft after you've written the strategy in comments. This is fine if you then read every line and could reproduce it. It's a trap if you paste and move on."*

I think sometimes I am in the gray zone. Yeah I understand what the script does, but it's written very nicely and I might not be able to reproduce is 1:1 or close to that efficiency.

##### AES-ECB-CPA-HTTP
9.11.26 15:20
WTF is that name my dude.

```
hacker@cryptography~aes-ecb-cpa-http:~$ cat /challenge/run 
#!/usr/bin/exec-suid -- /usr/bin/python3 -I

from Crypto.Cipher import AES
from Crypto.Util.Padding import pad
from Crypto.Random import get_random_bytes

import tempfile
import sqlite3
import random
import flask
import os

app = flask.Flask(__name__)

class TemporaryDB:
    def __init__(self):
        self.db_file = tempfile.NamedTemporaryFile("x", suffix=".db")

    def execute(self, sql, parameters=()):
        connection = sqlite3.connect(self.db_file.name)
        connection.row_factory = sqlite3.Row
        cursor = connection.cursor()
        result = cursor.execute(sql, parameters)
        connection.commit()
        return result

key = get_random_bytes(16)
cipher = AES.new(key=key, mode=AES.MODE_ECB)

db = TemporaryDB()
# https://www.sqlite.org/lang_createtable.html
db.execute("""CREATE TABLE secrets AS SELECT ? AS flag""", [open("/flag").read()])

@app.route("/", methods=["GET"])                                                                                                             
def challenge_get():
    query = flask.request.args.get("query") or "'A'"

    try:
        sql = f'SELECT {query} FROM secrets'
        print(f"DEBUG: {sql=}")
        pt = db.execute(sql).fetchone()[0]
    except sqlite3.Error as e:
        flask.abort(500, f"Query: {query}\nError: {e}")
    except TypeError:
        # no records found
        pt = "A"

    ct = cipher.encrypt(pad(pt.encode(), cipher.block_size))

    return f"""
        <html><body>Welcome to pwn.secret!
        <form>SELECT <input type=text name=query value='{query}'> FROM secrets<br><input type=submit value=Submit></form>
        <hr>
        <b>Query:</b> <pre>{sql}</pre><br>
        <b>Results:</b><pre>{ct.hex()}</pre>
        </body></html>
    """

app.secret_key = os.urandom(8)
app.config['SERVER_NAME'] = f"challenge.localhost:80"
app.run("challenge.localhost", 80)
```
So maybe an SQL oracle to get the flag? like something shows up if valid and not if not.
We already know the start of the flag, so lets try.

```
Welcome to pwn.secret!
SELECT "p" FROM secrets
Query:

SELECT "p" FROM secrets


Results:

610ecf54627e097680ec4bed26e40a2c
```

I need to find a way to somehow validate this gibrish.

VERY INTERESTING!
It selects and prints one result with the cipher flag if correct and a whole other one if incorrect.

```
Welcome to pwn.secret!

SELECT flag FROM secrets WHERE flag LIKE "example%" -- FROM secrets


Results:

73d243868e4fd262f39f412295fd6848
```
VS
```

SELECT flag FROM secrets WHERE flag LIKE "pwn.college{%" -- FROM secrets


Results:

40f0da67770415cdc9a220f74483c9fc0ba997c0b43ee60ad75f361825768f772efda4a62520260e5e0c0d68618baa2c99587de486be6d0194fc8b8368b2dc94
```

Now we just need a script that runs on this website and checks the flag until it hits a } !
There shouldn't be a decoy flag. I am trying to generate a script but to no avail.


```
#!/usr/bin/env python3
import re, sys, requests

URL = "http://challenge.localhost/"
S = requests.Session()


def fetch(where):
    r = S.get(URL, params={"query": f"flag FROM secrets WHERE {where} -- "}, timeout=15)
    r.raise_for_status()
    return r.text


def cipher(text):
    m = re.search(r"Results:.*?([0-9a-fA-F]{32,})", text, re.DOTALL)
    if m:
        return m.group(1).lower()
    m = re.search(r"([0-9a-fA-F]{32,})", text)          # fallback restored
    return m.group(1).lower() if m else None


EMPTY_TXT = fetch("1=0")
EMPTY = cipher(EMPTY_TXT)
if EMPTY is None:
    print("[!] couldn't parse 'Results:' cipher. First 1500 chars:", flush=True)
    print(EMPTY_TXT[:1500])
    sys.exit(1)
print(f"[*] empty cipher = {EMPTY} (len={len(EMPTY)})", flush=True)


def matched(where):
    c = cipher(fetch(where))
    return c is not None and len(c) > len(EMPTY)


def row_len(off):
    for n in range(1, 400):
        if matched(f"LENGTH(flag) = {n} LIMIT 1 OFFSET {off}"):
            return n


def char_at(off, pos):
    lo, hi = 0, 128
    while lo < hi:
        mid = (lo + hi) // 2
        if matched(f"unicode(substr(flag, {pos}, 1)) > {mid} LIMIT 1 OFFSET {off}"):
            lo = mid + 1
        else:
            hi = mid
    return lo


rows = []
for off in range(32):
    if not matched(f"1=1 LIMIT 1 OFFSET {off}"):
        print(f"[!] row[{off}]: no match, stopping", flush=True)
        break
    n = row_len(off)
    if not n:
        print(f"[!] row[{off}]: length unknown", flush=True)
        continue
    print(f"[*] row[{off}] len={n}: ", end="", flush=True)
    s = "".join(chr(char_at(off, i)) for i in range(1, n + 1))
    print(repr(s), flush=True)
    rows.append(s)

if not rows:
    print("[-] nothing extracted")
    sys.exit(1)

best = max(rows, key=lambda s: (
    s.strip().endswith("}"),
    bool(re.fullmatch(r"pwn\.college\{[0-9a-f]+\}", s.strip())),
    len(s.strip()),
))
print(f"\nFLAG: {best.strip()}")
```
IDK why so complicated, It should have been very simple. Well... I don't know how to script by hand. Not cool.

##### AES-ECB-CPA-HTTP-BASE64
Same stuff just base64.

now lets try to not overcomplicate this.

Apparently LIKE in SQL is case insensitive.
```
#!/usr/bin/env python3

import string, sys, requests

  

URL = "http://challenge.localhost/"

WRONG = "X6ipJ/b/IvOvxg+BBldm1g=="

BAD = set('"\'\\*?')                       # only break-SQL chars; _ and % harmless under GLOB

candidates = [c for c in string.printable if not c.isspace() and c not in BAD]

  
  

def is_correct(prefix):

    q = f'flag FROM secrets WHERE flag GLOB "{prefix}*" -- FROM secrets'

    try:

        r = requests.get(URL, params={"query": q}, timeout=10)

    except requests.RequestException:

        return False

    if r.status_code != 200:

        return False

    return WRONG not in r.text

  
  

flag = "pwn.college{"

print(flag, flush=True)

  

while True:

    for c in candidates:

        if is_correct(flag + c):

            flag += c

            print(f"{c}  ->  {flag}", flush=True)

            if c == "}":

                print(f"\nFLAG: {flag}")

                sys.exit(0)

            break

    else:

        print(f"[-] stuck at {flag}")

        sys.exit(1)
```
Debugged by hand because DeepSeek sometimes sucks.

YAY!

##### AES-ECB-CPA-Suffix
What did I just (tried to) read???
```
#!/usr/bin/exec-suid -- /usr/bin/python3 -I

from Crypto.Cipher import AES
from Crypto.Util.Padding import pad
from Crypto.Random import get_random_bytes

flag = open("/flag", "rb").read().strip()

key = get_random_bytes(16)
cipher = AES.new(key=key, mode=AES.MODE_ECB)

while True:
    print("Choose an action?")
    print("1. Encrypt chosen plaintext.")
    print("2. Encrypt the tail end of the flag.")
    if (choice := int(input("Choice? "))) == 1:
        pt = input("Data? ").strip().encode()
    elif choice == 2:
        length = int(input("Length? "))
        pt = flag[-length:]
    else:
        break

    ct = cipher.encrypt(pad(pt, cipher.block_size))
    print(f"Result: {ct.hex()}")
```
So, the same thing but from the end? So each time I can only decrypt 16 bytes/chars?

```
hacker@cryptography~aes-ecb-cpa-suffix:~$ /challenge/run 
Choose an action?
1. Encrypt chosen plaintext.
2. Encrypt the tail end of the flag.
Choice? 1
Data? }
Result: bf4294380854c8b97d65200c297499c6
Choose an action?
3. Encrypt chosen plaintext.
4. Encrypt the tail end of the flag.
Choice? 2
Length? 1
Result: bf4294380854c8b97d65200c297499c6
Choose an action?
5. Encrypt chosen plaintext.
6. Encrypt the tail end of the flag.
Choice? 
```
Yeah, seems like it.
I feel bad about not being able to produce a script by myself. I think I will try to tamper with the first CPA challenge.

```
#!/usr/bin/env python3

from pwn import *

import string

  

context.log_level = "error"

io = process("/challenge/run")

  

BLOCK = 16

HEX   = BLOCK * 2   # 32 hex chars per block

  

def enc_chosen(data: bytes) -> str:

    io.recvuntil(b"Choice? ")

    io.sendline(b"1")

    io.recvuntil(b"Data? ")

    io.sendline(data)

    io.recvuntil(b"Result: ")

    return io.recvline().strip().decode()

  

def enc_flag(length: int) -> str:

    io.recvuntil(b"Choice? ")

    io.sendline(b"2")

    io.recvuntil(b"Length? ")

    io.sendline(str(length).encode())

    io.recvuntil(b"Result: ")

    return io.recvline().strip().decode()

  

# Skip whitespace: the service likely does input().strip()

candidates = [c.encode() for c in string.printable if not c.isspace()]

  

flag_rev = b""          # recovered bytes, LAST flag byte first

  

for k in range(1, 300):

    suffix        = flag_rev[::-1]              # = flag[-k+1:], correct order

    target_block  = enc_flag(k)[:HEX]           # block 0 = E(flag[-k:])[0:16]

  

    found = None

    for c in candidates:

        if enc_chosen(c + suffix)[:HEX] == target_block:

            found = c

            break

  

    if found is None:

        print(f"[!] no match at k={k}, block={target_block}")

        break

  

    flag_rev += found

    cur = flag_rev[::-1]

    print(f"[+] k={k:3d}: {found.decode()!r} -> {cur.decode(errors='replace')}")

  

    # Stop when the reverse-build reaches the known prefix

    if cur.startswith(b"pwn.college{"):

        break

  

print(f"\nFlag: {flag_rev[::-1].decode()}")

io.close()
```

##### AES-ECB-CPA-Prefix
10.11.26 15:26

```
hacker@cryptography~aes-ecb-cpa-prefix:~$ cat /challenge/run 
#!/usr/bin/exec-suid -- /usr/bin/python3 -I

from Crypto.Cipher import AES
from Crypto.Util.Padding import pad
from Crypto.Random import get_random_bytes

flag = open("/flag", "rb").read().strip()

key = get_random_bytes(16)
cipher = AES.new(key=key, mode=AES.MODE_ECB)

for n in range(31337):
    print("")
    print("Choose an action?")
    print("1. Encrypt chosen plaintext.")
    print("2. Prepend something to the flag.")
    if (choice := int(input("Choice? "))) == 1:
        pt = input("Data? ").strip().encode()
    elif choice == 2:
        pt = input("Data? ").strip().encode() + flag
    else:
        break

    padded_pt = pad(pt, cipher.block_size) if len(pt)%cipher.block_size else pt
    ct = cipher.encrypt(padded_pt)
    print(f"Result: {ct.hex()}")

    if n == 0:
        print("I'm here to help!")
        print("For the first 10, I will split them into blocks for you!")
        print("After this, you'll have to split them yourself.")
    if n < 10:
        print(f"# of blocks: {len(ct)//16}.")
        for n,i in enumerate(range(0, len(ct)-15, 16), start=1):
            print(f"Block {n}: {ct[i:i+16].hex()}")
```
My first thought is that we are prepending data to the start of the flag in order to push the rest of the flag to a new block and.... here I am stuck.

```
Choose an action?
1. Encrypt chosen plaintext.
2. Prepend something to the flag.
Choice? 2
Data? aaa
Result: 8e9ffbf160d62ac1d582da744bba484f e5d8e7d4f8b8f4adab2bf4330d82b571 3021e338a46f7652ecbc4112fde12936 63007554771a3df563603ca1c27097a8
I'm here to help!
For the first 10, I will split them into blocks for you!
After this, you'll have to split them yourself.
# of blocks: 4.
Block 1: 8e9ffbf160d62ac1d582da744bba484f
Block 2: e5d8e7d4f8b8f4adab2bf4330d82b571
Block 3: 3021e338a46f7652ecbc4112fde12936
Block 4: 63007554771a3df563603ca1c27097a8

Choose an action?
1. Encrypt chosen plaintext.
2. Prepend something to the flag.
Choice? 2 
Data? AAAAAAAAAAAAAA
Result: f960651616bced37d95899c271232fa1 76f98355b70744628d10d92f67316122 5ac7a6ce6044195a59008835cdaacb11 174261efc94a440f64db26b920033b30 9f73e3228670f0ec12ce68b21c7953c2
# of blocks: 5.
Block 1: f960651616bced37d95899c271232fa1
Block 2: 76f98355b70744628d10d92f67316122
Block 3: 5ac7a6ce6044195a59008835cdaacb11
Block 4: 174261efc94a440f64db26b920033b30
Block 5: 9f73e3228670f0ec12ce68b21c7953c2

Choose an action?
1. Encrypt chosen plaintext.
2. Prepend something to the flag.
Choice? 
```
AAAApwn.college{
Lets do something with that. It's 16 bytes.

```
Choose an action?
1. Encrypt chosen plaintext.
2. Prepend something to the flag.
Choice? 1
Data? AAAApwn.college{
Result: 9b255d793b510bbba91e83831ab0f37c
# of blocks: 1.
Block 1: 9b255d793b510bbba91e83831ab0f37c

Choose an action?
1. Encrypt chosen plaintext.
2. Prepend something to the flag.
Choice? 2
Data? AAAA
Result: 9b255d793b510bbba91e83831ab0f37c2a8949dd4b18ac02db379e4ac3bd5c85bde6b48d5faf6cccd1c4238dd29247ceeffc2f21b991cdee418502ec3b2fbb30
# of blocks: 4.
Block 1: 9b255d793b510bbba91e83831ab0f37c
Block 2: 2a8949dd4b18ac02db379e4ac3bd5c85
Block 3: bde6b48d5faf6cccd1c4238dd29247ce
Block 4: effc2f21b991cdee418502ec3b2fbb30

Choose an action?
1. Encrypt chosen plaintext.
2. Prepend something to the flag.
Choice? 
```
First blocks are Identical!
now I believe we can brute force to see the next byte, if it's equal to the first section of block 2.
Each 2 hex chars is one byte. Remeber it.

```
This is the output of a program:

Choose an action?
1. Encrypt chosen plaintext.
2. Prepend something to the flag.
Choice? 1
Data? AAAApwn.college{
Result: 9b255d793b510bbba91e83831ab0f37c
# of blocks: 1.
Block 1: 9b255d793b510bbba91e83831ab0f37c

Choose an action?
1. Encrypt chosen plaintext.
2. Prepend something to the flag.
Choice? 2
Data? AAAA
Result: 9b255d793b510bbba91e83831ab0f37c2a8949dd4b18ac02db379e4ac3bd5c85bde6b48d5faf6cccd1c4238dd29247ceeffc2f21b991cdee418502ec3b2fbb30
# of blocks: 4.
Block 1: 9b255d793b510bbba91e83831ab0f37c
Block 2: 2a8949dd4b18ac02db379e4ac3bd5c85
Block 3: bde6b48d5faf6cccd1c4238dd29247ce
Block 4: effc2f21b991cdee418502ec3b2fbb30

Choose an action?
1. Encrypt chosen plaintext.
2. Prepend something to the flag.
Choice? 


I am writing some code some psudocode:

from pwn import *

import string

  

context.log_level = "error"

io = process("/challenge/run")

data = [c.encode() for c in string.printable if not c.isspace()]

for k in range(1, 300):

    io.recvuntil(b"Choice? ")

    io.sendline(b"1")

    io.recvuntil(b"Data? ")

    io.sendline(f'AAAApwn.college{{{data}')

    io.recvuntil(b"Result: ")

    return io.recvline().strip().decode()
    
    if 2 first bytes (4 chars of hex) = data
    
    print(f'AAAApwn.college{{{data}') #first byte of flag only
```

AAApwn.college{A

So I got the understanding right.
we need to know the first 15 bytes and leave only the last one to "guess". we bruteforce it and check if equal. using this genius code:
```
pad = (15 - i) mod 16
```
then we just increment `i` and check if equal.

I can't write this code by myself. Like wtf is even this. Yeah, I am not even trying because it would take days. But maybe thats the way. Maybe not, because I want to hack, not being a good scripter. IDK!

I gotta say it. The scripting has me fucked up. The logic is ok. Translating it to code? man. Is it bad? that I don't know how to code it by hand and have to rely on an LLM to do it? on the other hand, I am way more productive and even in school we used special calculators to calculate statistics. If we would have done it by hand it would take hours. So maybe I should look at it like a tool? Since I do understand what the script does and the logic behind the level.

13.11.26 15:55
I stopped writing scripts or at least understanding them since I started CPA.
I will now revisit them, understand the logic and write the script by hand.

##### CPA
We know that each flag starts with pwn.college{
We can encrypt any plaintext, and we can encrypt part of the flag.
To brute force the flag, we can encrypt the current known flag + 1 index, test if its equal to our current encrypted flag and continue the loop until we hit }.

```
from pwn import *

  

io = process("/challenge/run")

  

current_flag = "pwn.college{"

current_byte = ""

current_index = len(current_flag)

candidates = [c for c in string.printable if not c.isspace()]

  

while current_byte != "}":

    for c in candidates:

        io.recvuntil(b"Choice? ")

        io.sendline(b"1")

        io.recvuntil(b"Data? ")

        current_flag_temp = current_flag + c

        io.sendline(current_flag_temp.encode()) # I need to send bytes!

        io.recvuntil(b"Result: ")

        current_flag_encrypted = io.recvline().strip().decode()

  

        io.recvuntil(b"Choice? ")

        io.sendline(b"2")

        io.recvuntil(b"Index? ")

        io.sendline(b"0")

        io.recvuntil(b"Length? ")

        io.sendline(str(len(current_flag_temp)).encode())

  

        io.recvuntil(b"Result: ")

        flag_encrypted = io.recvline().strip().decode()

  

        if (current_flag_encrypted == flag_encrypted):

            current_flag = current_flag_temp

            current_byte = c

            print(f"flag: {current_flag}")
```
YES!

##### CPA-HTTP
```
^Chacker@cryptography~aes-ecb-cpa-http:~$ cat /challenge/run 
#!/usr/bin/exec-suid -- /usr/bin/python3 -I

from Crypto.Cipher import AES
from Crypto.Util.Padding import pad
from Crypto.Random import get_random_bytes

import tempfile
import sqlite3
import random
import flask
import os

app = flask.Flask(__name__)

class TemporaryDB:
    def __init__(self):
        self.db_file = tempfile.NamedTemporaryFile("x", suffix=".db")

    def execute(self, sql, parameters=()):
        connection = sqlite3.connect(self.db_file.name)
        connection.row_factory = sqlite3.Row
        cursor = connection.cursor()
        result = cursor.execute(sql, parameters)
        connection.commit()
        return result

key = get_random_bytes(16)
cipher = AES.new(key=key, mode=AES.MODE_ECB)

db = TemporaryDB()
# https://www.sqlite.org/lang_createtable.html
db.execute("""CREATE TABLE secrets AS SELECT ? AS flag""", [open("/flag").read()])

@app.route("/", methods=["GET"])                                                                                                             
def challenge_get():
    query = flask.request.args.get("query") or "'A'"

    try:
        sql = f'SELECT {query} FROM secrets'
        print(f"DEBUG: {sql=}")
        pt = db.execute(sql).fetchone()[0]
    except sqlite3.Error as e:
        flask.abort(500, f"Query: {query}\nError: {e}")
    except TypeError:
        # no records found
        pt = "A"

    ct = cipher.encrypt(pad(pt.encode(), cipher.block_size))

    return f"""
        <html><body>Welcome to pwn.secret!
        <form>SELECT <input type=text name=query value='{query}'> FROM secrets<br><input type=submit value=Submit></form>
        <hr>
        <b>Query:</b> <pre>{sql}</pre><br>
        <b>Results:</b><pre>{ct.hex()}</pre>
        </body></html>
    """

app.secret_key = os.urandom(8)
app.config['SERVER_NAME'] = f"challenge.localhost:80"
app.run("challenge.localhost", 80)
```

GOOF SQL!
```
flag FROM secrets WHERE flag GLOB 'pwn.college{*' --
```
Again, ends with }
Good try: 085c0f664a6ea6a48f5c3b705bb8107c888e3efff6e3724302ec669859dc2fafddd3614314c817d5693ba240c37b01d459de39dc1f34f72bbe6c4aef0ffbdc21
Otherwise not true.

```
import requests, string, re

  
  

url = "http://challenge.localhost/"

session = requests.Session()

allowed_chars = string.ascii_letters + string.digits + "-_.}"

current_flag = "pwn.college{"

current_byte = ""

  

query = f"flag FROM secrets WHERE flag GLOB '{current_flag}*' --"

  

payload = {"query": query}

  

response = session.get(url, params=payload)

flag_cipher = re.search(r"Results:</b>\s*<pre>(.*?)</pre>", response.text, re.S).group(1)

print(f"flag_cipher: {flag_cipher}")

while current_byte != "}":

    for c in allowed_chars:

        query_BF = f"flag FROM secrets WHERE flag GLOB '{current_flag + c}*' --"

        payload = {"query": query_BF}

        response = session.get(url, params=payload)

        current_cipher = re.search(r"Results:</b>\s*<pre>(.*?)</pre>", response.text, re.S).group(1)

  

        if (current_cipher == flag_cipher):

            current_byte = c

            current_flag = current_flag + current_byte

            print(current_flag)
```

Its more fun doing this by hand. taking a break. its 17:28

##### CPA_HTTP_B64
Exactly the same solution as the previous one since I am grabbing whatever it spits out and treating it as true/false.

##### CPA_Suffix
```
hacker@cryptography~aes-ecb-cpa-suffix:~$ cat /challenge/run
#!/usr/bin/exec-suid -- /usr/bin/python3 -I

from Crypto.Cipher import AES
from Crypto.Util.Padding import pad
from Crypto.Random import get_random_bytes

flag = open("/flag", "rb").read().strip()

key = get_random_bytes(16)
cipher = AES.new(key=key, mode=AES.MODE_ECB)

while True:
    print("Choose an action?")
    print("1. Encrypt chosen plaintext.")
    print("2. Encrypt the tail end of the flag.")
    if (choice := int(input("Choice? "))) == 1:
        pt = input("Data? ").strip().encode()
    elif choice == 2:
        length = int(input("Length? "))
        pt = flag[-length:]
    else:
        break

    ct = cipher.encrypt(pad(pt, cipher.block_size))
    print(f"Result: {ct.hex()}")
```

```
hacker@cryptography~aes-ecb-cpa-suffiallenge/run 
Choose an action?
1. Encrypt chosen plaintext.
2. Encrypt the tail end of the flag.
Choice? 2
Length? 17
Result: 46e754626f370a62c800e6807546e9432d2e23509bfae8e8a30d4126b709436c
Choose an action?
3. Encrypt chosen plaintext.
4. Encrypt the tail end of the flag.
Choice? 1
Data? }
Result: 2d2e23509bfae8e8a30d4126b709436c
Choose an action?
5. Encrypt chosen plaintext.
6. Encrypt the tail end of the flag.
Choice? 2
Length? 1
Result: 2d2e23509bfae8e8a30d4126b709436c
Choose an action?
7. Encrypt chosen plaintext.
8. Encrypt the tail end of the flag.
Choice? 1
Data? X}
Result: 4c8093f2fd94d437f4fb7930c9261127
Choose an action?
9. Encrypt chosen plaintext.
10. Encrypt the tail end of the flag.
Choice? 2
Length? 2
Result: 2740df0d2ca3e3635889ee9b9c3ad2cb
Choose an action?
11. Encrypt chosen plaintext.
12. Encrypt the tail end of the flag.
Choice? 
```

We can try Yes/No oracle. up to 16 bytes of data.
after 16  bytes we need to move to a new block.
byte 1-15 
byte 16 - 31
byte 32 - 47
...

```
from pwn import *

  

io = process("/challenge/run")

  

counter_byte = 1

current_byte = ""

current_flag_encrypted = ""

current_flag_temp = ""

flag = ""

candidates = [c for c in string.printable if not c.isspace()]

  

while not (flag.startswith("pwn.") and flag.endswith("}")):

    for c in candidates:

        io.recvuntil(b"Choice? ")

        io.sendline(b"2")

        io.recvuntil(b"Length? ")

        io.sendline(str(len(current_flag_temp)).encode())

        io.recvuntil(b"Result: ")

        current_flag_encrypted = io.recvline().strip().decode()

  

        current_flag_temp = c + flag

        io.recvuntil(b"Choice? ")

        io.sendline(b"1")

        io.recvuntil(b"Data? ")

        io.sendline(current_flag_temp.encode())

        io.recvuntil(b"Result: ")

        current_byte = io.recvline().strip().decode()

        if (current_byte == current_flag_encrypted):

            flag = current_flag_temp

            current_byte = c

            counter_byte += 1

            if (counter_byte == 16):

                counter_byte = 1

            print(flag)

  

print(f"Flag is: {flag}")
```
Funny looking but works. and 100% by me.
Thats a win.

##### CPA_Prefix
15.11.26 11:00
```
hacker@cryptography~aes-ecb-cpa-prefix:~$ cat /challenge/run
#!/usr/bin/exec-suid -- /usr/bin/python3 -I

from Crypto.Cipher import AES
from Crypto.Util.Padding import pad
from Crypto.Random import get_random_bytes

flag = open("/flag", "rb").read().strip()

key = get_random_bytes(16)
cipher = AES.new(key=key, mode=AES.MODE_ECB)

for n in range(31337):
    print("")
    print("Choose an action?")
    print("1. Encrypt chosen plaintext.")
    print("2. Prepend something to the flag.")
    if (choice := int(input("Choice? "))) == 1:
        pt = input("Data? ").strip().encode()
    elif choice == 2:
        pt = input("Data? ").strip().encode() + flag
    else:
        break

    padded_pt = pad(pt, cipher.block_size) if len(pt)%cipher.block_size else pt
    ct = cipher.encrypt(padded_pt)
    print(f"Result: {ct.hex()}")

    if n == 0:
        print("I'm here to help!")
        print("For the first 10, I will split them into blocks for you!")
        print("After this, you'll have to split them yourself.")
    if n < 10:
        print(f"# of blocks: {len(ct)//16}.")
        for n,i in enumerate(range(0, len(ct)-15, 16), start=1):
            print(f"Block {n}: {ct[i:i+16].hex()}")
```

1. AAAAAAAAAAAAAAAp
2. AAAAAAAAAAAAAAA
These should be the same
as well as
AAAApwn.college{
AAAA
So each time I need to make the mystery byte as the last byte.
Starting with "pwn.college{", ending with "}".

AAAAApwn.college{

b345544244a86c1703118438b93f41a7
f01794f5c37bfeead023841a870a3003

pwn.college{EdTy

It get stucks here because of
padding = abs((32 - len(flag))) % 16
If padding is 0 I actually need it to be 16!

pwn.college{EdTy
AAAAAAAAAAAAAAA

MAN! I was sitting on this for hours.
its 13:00 now.

All I needed was (15-len(flag))%16

```
from pwn import *

  

io = process("/challenge/run")

current_byte = ""

block_cipher = ""

flag_temp = ""

flag = "pwn.college{"

block_index = 0

block_size = 32

  

candidates = [c for c in string.printable if not c.isspace()]

  

while not (flag.startswith("pwn.college{") and flag.endswith("}")):

    for c in candidates:

        start = block_index * block_size

        end = start + block_size

        padding = (15 - len(flag)) % 16

        io.recvline(b"Choice? ")

        io.sendline(b"2")

        io.recvline(b"Data? ")

        io.sendline(((padding) * "A").encode())

        io.recvuntil(b"Result: ")

        flag_temp = io.recvline(keepends=False).strip().decode()

        flag_temp = flag_temp[start:end]

        io.recvline(b"Choice? ")

        io.sendline(b"1")

        io.recvline(b"Data? ")

        io.sendline(((padding) * "A" + flag + c).encode())

        io.recvuntil(b"Result: ")

        block_cipher = io.recvline(keepends=False).strip().decode()

        block_cipher = block_cipher[start:end]

  

        if (flag_temp == block_cipher):

            if (padding) == 0:  

                block_index += 1

            current_byte = c

            flag = flag + current_byte

            print(flag)
```
For that I peeked the DeepSeek answer. Micro Cheating?? Maybe. But I didn't use % since middle school. Man. MAYN!!

##### CPA_Prefix_2
This one I didn't even do with deepseek. Since I wrote the code myself, I understand the logic. The people on discord were right, I should have done it myself earlier.
anyways, lets try it completely by myself!

```
hacker@cryptography~aes-ecb-cpa-prefix-2:~$ cat /challenge/run 
#!/usr/bin/exec-suid -- /usr/bin/python3 -I

from Crypto.Cipher import AES
from Crypto.Util.Padding import pad
from Crypto.Random import get_random_bytes

flag = open("/flag", "rb").read().strip()

key = get_random_bytes(16)
cipher = AES.new(key=key, mode=AES.MODE_ECB)

for n in range(31337):
    print("")
    print("Choose an action?")
    print("1. Encrypt chosen plaintext.")
    print("2. Prepend something to the flag.")
    if (choice := int(input("Choice? "))) == 1:
        pt = input("Data? ").strip().encode()
    elif choice == 2:
        pt = input("Data? ").strip().encode() + flag
    else:
        break

    padded_pt = pad(pt, cipher.block_size)
    ct = cipher.encrypt(padded_pt)
    print(f"Result: {ct.hex()}")
```


Well. The previous code works on this level because the core logic did not change.
The only thing was that padding was added, so a 16 byte text also got padded and then encrypted. Since I am moving block by block, the core logic is exactly the same. More importantly and more precise, I am encrypting 16 bytes of data each time due to my padding code, and I am ignoring the added padding in encryption anyways.

##### CPA_Prefix_Miniboss
The challenge explains that it will be hard building a code book. I didn't use a codebook at all! I should probably learn how to use it as well. I'll watch a video or smth like that.

```
hacker@cryptography~aes-ecb-cpa-prefix-miniboss:~$ cat /challenge/run 
#!/usr/bin/exec-suid -- /usr/bin/python3 -I

from Crypto.Cipher import AES
from Crypto.Util.Padding import pad
from Crypto.Random import get_random_bytes

flag = open("/flag", "rb").read().strip()
key = get_random_bytes(16)
cipher = AES.new(key=key, mode=AES.MODE_ECB)

while True:
    pt = bytes.fromhex(input("Data? ").strip()) + flag
    ct = cipher.encrypt(pad(pt, cipher.block_size))
    print(f"Ciphertext: {ct.hex()}")
```

Input is hex only. Input gets appended to the flag and gets encrypted.

Maybe I should have learned codebooks???

pwn.college{ = 24 hex chars

after 10 hex chars a new block gets added.

We want to keep the last char the mystery char, like the previous challenge:

FLAG:
06ec0f6ee71c2a42699a8714ad643fcf = pwn.college{ + 4 chars of flag
d0b3d36e312c7efa772e7780f13bf602
c731ff877c5c32656bbaa259e016c64e
ca223a4aa64974f747bd926ccaf8743a

Data? 41414170776e2e636f6c6c6567657b62 = AAApwn.college{b
Ciphertext:
99ef0dbc99444691302e1331c349a46d
06ec0f6ee71c2a42699a8714ad643fcf
d0b3d36e312c7efa772e7780f13bf602
c731ff877c5c32656bbaa259e016c64e
ca223a4aa64974f747bd926ccaf8743a

We can see that he last blocks are the same since i encrypted 16 bytes of data, thats obvious...

Data? 4141414170776e2e636f6c6c6567657b62 AAAApwn.college{b
Ciphertext:
f05ed897697d643beb4870ac22564e22
c2dc23bca6fafa66625e7b24aab66066
dda3c6cefc9ad2a052520932e959a696
ec5a98089db24e315c458f5b0401d91e
ab3e0e21b1c676612f25b7ebda92eb1


I defiantly need to control the prefix and leave the last byte to brute force it.

Oh wait. We want to check against AAA, that will leave the last byte as mystery.
AAApwn.college{

b005245f3befedd0b8f784aae98ba318 = AAApwn.college{somebyte
18e011cd97875f49468698c0d02d94b9
da7551fdd1aea37b84edbd2e3042bf77
1ab503c4122fa40367f382b2b7f3f9a2


17.11.26 16:39
I've delt with some shit, now lets get back to work.
So basically I need to do:
AAAAAAAAAAAAAAAx
and compare it against just AAAAAAAAAAAAAAA
each time fill a block of 16 bytes. 
So 15 bytes to append to the flag to get the first byte, against 16 bytes with the last one being c 

I was stuck for a while, I think the problem was that I sent c as string and not as hex.

Data? aaaaaaaaaaaaaaaaaaaaaaaaaaaaaa70
Ciphertext: 99e326538a6432df72b24876bbdd77ac..
Data? aaaaaaaaaaaaaaaaaaaaaaaaaaaaaa  
Ciphertext: 99e326538a6432df72b24876bbdd77ac..
Data? 

Ok so logic works, but my code doesn't work!

17:24
Allah Hu Akbar.

```
from pwn import *

  

io = process("/challenge/run")

  

current_byte = ""

block_cipher = ""

flag_temp = ""

flag = ""

block_index = 0

block_size = 32

  

candidates = [c for c in string.printable if not c.isspace()]

  

while not (flag.startswith("pwn.college{") and flag.endswith("}")):

    for c in candidates:

        start = block_index * block_size

        end = start + block_size

        padding = (15 - len(flag)) % 16

        io.recvuntil(b"Data? ")

        io.sendline(((padding) * 2 * "a").encode())

        io.recvuntil(b"Ciphertext: ")

        block_cipher = io.recvline(drop=False).strip().decode()

        block_cipher = block_cipher[start:end]

        io.recvuntil(b"Data? ")

        io.sendline(((padding) * 2 * "a" + flag.encode("utf-8").hex() + c.encode("utf-8").hex()).encode()) # Sending c as hex

        io.recvuntil(b"Ciphertext: ")

        flag_temp = io.recvline(drop=False).strip().decode()

        flag_temp = flag_temp[start:end]

        if (flag_temp == block_cipher):

            flag = flag + c

            print(flag)

            if (padding == 0):

                block_index += 1
```

Imma take a break, Its been an hour.
##### BOSS!!!!!!
```
hacker@cryptography~aes-ecb-cpa-prefix-boss:~$ cat /challenge/run 
#!/usr/bin/exec-suid -- /usr/bin/python3 -I

from base64 import b64encode
from Crypto.Cipher import AES
from Crypto.Util.Padding import pad
from Crypto.Random import get_random_bytes

import tempfile
import sqlite3
import flask
import os

app = flask.Flask(__name__)

class TemporaryDB:
    def __init__(self):
        self.db_file = tempfile.NamedTemporaryFile("x", suffix=".db")

    def execute(self, sql, parameters=()):
        connection = sqlite3.connect(self.db_file.name)
        connection.row_factory = sqlite3.Row
        cursor = connection.cursor()
        result = cursor.execute(sql, parameters)
        connection.commit()
        return result

key = get_random_bytes(16)
cipher = AES.new(key=key, mode=AES.MODE_ECB)

db = TemporaryDB()
# https://www.sqlite.org/lang_createtable.html
db.execute("""CREATE TABLE posts AS SELECT ? AS content""", [open("/flag", "rb").read().strip()])

@app.route("/", methods=["POST"])
def challenge_post():
    content = flask.request.form.get("content").encode('latin1')
    db.execute("INSERT INTO posts VALUES (?)", [content])
    return flask.redirect(flask.request.path)

@app.route("/reset", methods=["POST"])
def challenge_reset():
    db.execute("DELETE FROM posts WHERE ROWID > 1")
    return flask.redirect("/")

@app.route("/", methods=["GET"])
def challenge_get():
    pt = b"|".join(post["content"] for post in db.execute("SELECT content FROM posts ORDER BY ROWID DESC").fetchall())
    ct = cipher.encrypt(pad(pt, cipher.block_size))

    return f"""
        <html><body>Welcome to pwn.secret!
        <form method=post>Post a secret:<input type=text name=content><input type=submit value=Submit></form>
        <form method=post action=reset><input type=submit value="Reset Database"></form>
        <hr>
        <b>Encrypted backup:</b><pre>{b64encode(ct).decode()}</pre>
        </body></html>
    """

app.secret_key = os.urandom(8)
app.config['SERVER_NAME'] = "challenge.localhost:80"
app.run("challenge.localhost", 80)
```

So the encrypted backup at reset shows the flag. Each time I submit something it adds it to the DB and prints the whole DB as encrypted and base64.
Maybe I can use an SQLi to somehow only print the first byte of flag and continue?

Maybe? I can't think of anything atm.

18:30 18.11.26

The data gets sorted by last in first out, so:

post_3|post_2|post_1|flag

and all of it gets encrypted as a whole and b64.
the b64 part is unimportant since I'll work with hex anyways.

Original:
327acb70ce1f18ea53476ab63f358245cd479dbc5f2df01d7849fc08c4d4c86dac94b28c3ecbc9b741bcc7dbd5e8cf55a2bc2e9896eb478ae9f49473784447d4

15 A's: (one block added)
f0bc82682ebef816546e9f50a7562b19 327acb70ce1f18ea53476ab63f358245cd479dbc5f2df01d7849fc08c4d4c86dac94b28c3ecbc9b741bcc7dbd5e8cf55a2bc2e9896eb478ae9f49473784447d4

Adding 16 bytes will be resulted in 17 bytes due to the pipe.

how do I get rid of this damn pipe?

I can't think of a way to prepend bytes to the flag, so I can't isolate it.
Maybe some SQLi to print the flag as an object and then I can add 15-0 bytes to it like the last level?
like AAA + flag? like POST[1] or some other SQL syntax shitty thingy?

No SQLi but I can append bytes and push the end of the flag to a new block byte by byte. But then how do I avoid this damn pipe? because I will have to compare the data to:
}
vs
}|

IDK. Taking a break its 19:30 now.
I am not learning enough...

20.11.26 19:49

76f5ccb469a66ac977ef22b59e17a772fbc9c5c3a4c2b81ea5050d23089756db01157fb31e57a264ce5cf6011bde41e95434fc5840dd3a4562408363323b1a20

16 A's

a36e58c2031ad25b1dd282d9c236500dfcd6e2e32e9ed05691f5c6cbdd52e4f66590d3cdafccbb6af8bebd3e4cee2b14258053944b055ad6b6bdf2935feda042 be33bf413a7a72c119d19c5498953d87
the last part should be equal to }
because:


15 A's
ca964325222674fe7e4380fc4213a9ff  = AAAAAAAAAAAAAAA|
76f5ccb469a66ac977ef22b59e17a772fbc9c5c3a4c2b81ea5050d23089756db01157fb31e57a264ce5cf6011bde41e95434fc5840dd3a4562408363323b1a20

So I know how to isolate the flag, but I can't think of a way to isolate my own input to try to equal it to it. I am very tempted to find a clue somehow.
The pipe is inserted after each entry. My attempt can't be at the end.
What if I need to guess the flag from the start? 
(demo flag) X = padding
AAAAAAAAAAAAAAAA
|pwn.college{wY9
5WkIw1Wk1DAtUba-
uoqoOzy6.ddDNywS
M3QDN3EzW}XXXXXX

I asked an LLM for a clue. It gave a good one. Cheating? idk. maybe?

14 A's + one | + ?
vs 
14 A's

AAAAAAAAAAAAAA|?
AAAAAAAAAAAAAA|p |n.college{wY95WkIw1Wk1DAtUqq-uoqoOzy6.ddDNywSM3QDN3EzW}

Ill implement this later on/tomorrow.

21.11.26 12:17
I could have find it by myself with a bit more time, probably. Maybe. I don't really know...

```
import base64

import requests, string, re

from urllib.parse import urljoin

  

url = "http://challenge.localhost/"

session = requests.Session()

candidates = [c for c in string.printable if not c.isspace()]

current_flag = ""

current_byte = ""

flag = ""

block_index = 0

block_size = 32

  
  

while not (flag.startswith("pwn.college{") and flag.endswith("}")):

    for c in candidates:

        start = block_index * block_size

        end = start + block_size

        padding = (14 - len(flag)) % 16

  

        current_byte = padding * "A" + "|" + flag + c

        current_flag = padding * "A"

        response = session.post(url, data={"content": current_flag})

  

        flag_cipher = re.search(r"Encrypted backup:</b>\s*<pre>(.*?)</pre>", response.text, re.S).group(1)

        raw_bytes = base64.b64decode(flag_cipher)

        flag_cipher = raw_bytes.hex()

        flag_cipher = flag_cipher[start:end]

        session.post(urljoin(url, "/reset"))

  

        response = session.post(url, data={"content": current_byte})

  

        current_byte = re.search(r"Encrypted backup:</b>\s*<pre>(.*?)</pre>", response.text, re.S).group(1)

        raw_bytes = base64.b64decode(current_byte)

        current_byte = raw_bytes.hex()

        current_byte = current_byte[start:end]

        session.post(urljoin(url, "/reset"))

        if (current_byte == flag_cipher):

            if (padding) == 0:  

                block_index += 1

            flag = flag + c

            print(flag)

            break
```

finished at 13:04. Minor help from an LLM with requests and little bugs. Finally, lets get a move on.
If I wasn't in a rush I should have done it by myself. Catching bugs, testing it by myself... It feels a bit like cheating, getting help from am LLM. Even a tiny bit.

##### CBC
22.11.26 18:23
I watched a great video about CBC 1 bit flip attack. Not sure if it's relevant here though.

```
#!/usr/bin/exec-suid -- /usr/bin/python3 -I

from Crypto.Cipher import AES
from Crypto.Util.Padding import pad
from Crypto.Random import get_random_bytes

flag = open("/flag", "rb").read()

key = get_random_bytes(16)
cipher = AES.new(key=key, mode=AES.MODE_CBC)
ciphertext = cipher.iv + cipher.encrypt(pad(flag, cipher.block_size))

print(f"AES Key (hex): {key.hex()}")
print(f"Flag Ciphertext (hex): {ciphertext.hex()}")
```

AES Key (hex): ae5769fc518e69d79bd74a0308e06848
Flag Ciphertext (hex): 8967a914a121cb24dc96491fccd19616a08c9fee85c77eaae1aa7a188e272306ffa8c7696c08c325e11cc81bef8b4d0b04e083f2c67037a0fbbbeabb55dbdefd6be1f106299857bde5123a90f4388976

```
import base64

from Crypto.Cipher import AES

from Crypto.Util.Padding import unpad

from pwn import *

  

def decrypt_aes_cbc(cipher_b64: str, key: bytes) -> str:

    raw_data = base64.b64decode(cipher_b64)

  

    iv = raw_data[:16]

    ciphertext = raw_data[16:]

  

    cipher = AES.new(key, AES.MODE_CBC, iv)

    padded_plaintext = cipher.decrypt(ciphertext)

  

    plaintext = unpad(padded_plaintext, AES.block_size)

  

    return plaintext.decode("utf-8")

  

io = process("/challenge/run")

  
  

io.recvuntil(b"AES Key (hex): ")

key_hex = io.recvline().strip().decode()

my_key = bytes.fromhex(key_hex)

io.recvuntil(b"Flag Ciphertext (hex): ")

flag_cipher_hex = io.recvline().strip().decode()

raw_bytes = bytes.fromhex(flag_cipher_hex)

b64_bytes = base64.b64encode(raw_bytes)

my_cipher = b64_bytes.decode("utf-8")

  

decrypted_text = decrypt_aes_cbc(my_cipher, my_key)

print(decrypted_text)
```

##### CBC Tampering
Well, I don't really understand how CBC works. It's like ECB but it XORs each block. The first one gets XORed with an IV, a random data block, then it XORed against the first block and so on?
Then on decryption it XORed against the previous ciphertext and against the IV in the begining.

Worker:
```
hacker@cryptography~aes-cbc-tampering:~$ cat /challenge/worker 
#!/usr/bin/exec-suid -- /usr/bin/python3 -I

from Crypto.Cipher import AES
from Crypto.Util.Padding import unpad
from Crypto.Random import get_random_bytes

import time
import sys

key = open("/challenge/.key", "rb").read()

while line := sys.stdin.readline():
    if not line.startswith("TASK: "):
        continue
    data = bytes.fromhex(line.split()[1])
    iv, ciphertext = data[:16], data[16:]

    cipher = AES.new(key=key, mode=AES.MODE_CBC, iv=iv)
    try:
        plaintext = unpad(cipher.decrypt(ciphertext), cipher.block_size).decode('latin1')
    except ValueError as e:
        print("Error:", e)
        continue

    print(f"Hex of plaintext: {plaintext.encode('latin1').hex()}")
    print(f"Received command: {plaintext}")
    if plaintext == "sleep":
        print("Sleeping!")
        time.sleep(1)
    elif plaintext == "flag!":
        print("Victory! Your flag:")
        print(open("/flag").read())
    else:
        print("Unknown command!")
```

dispatcher:

```
hacker@cryptography~aes-cbc-tampering:~$ cat /challenge/dispatcher 
#!/usr/bin/exec-suid -- /usr/bin/python3 -I

import os

from Crypto.Cipher import AES
from Crypto.Util.Padding import pad
from Crypto.Random import get_random_bytes

key = open("/challenge/.key", "rb").read()
cipher = AES.new(key=key, mode=AES.MODE_CBC)
ciphertext = cipher.iv + cipher.encrypt(pad(b"sleep", cipher.block_size))

print(f"TASK: {ciphertext.hex()}")
```

23.11.26 15:33
I must change the IV in some way to get the flag.
Since the data is only "sleep"/"flag!", it will take only one block. So 1 block of IV and 1 of cipher text.
```
hacker@cryptography~aes-cbc-tampering:~$ /challenge/dispatcher 
TASK: 898783ea1a27140fa5c294cf0753d076f9cb02ad85b813df2b9d2a769eea9d3a
```

898783ea1a27140fa5c294cf0753d076f9cb02ad85b813df2b9d2a769eea9d3a
First is IV, second is "sleep".

Ok. I need to change the bytes in the IV. one by one to change sleep into flag!
Lets take this as an example:
TASK: 898783ea1a27140fa5c294cf0753d076f9cb02ad85b813df2b9d2a769eea9d3a
898783ea1a27140fa5c294cf0753d076 IV
f9cb02ad85b813df2b9d2a769eea9d3 TEXT (keeping unchanged)

89 87 83 ea 1a 27 14 0f a5 c2 94 cf 07 53 d0 76
First 5 bytes are our data, the remaining are padding.
sleep = 73 6C 65 65 70
flag! = 66 6C 61 67 21
He need to calculate the difference in each byte and XOR it in the cipher text.
73 XOR 66 = 15
6C XOR 6C = 0
65 XOR 61 = 4
65 XOR 67 = 2
70 XOR 21 = 51

89 XOR 15 = 9c
87 XOR 0 = 87
83 XOR 4 = 87
ea XOR 2 = e8
1a XOR 51 = 4b

Changed IV: 9c8787e84b  Remaning IV: d6b204c4ecb1d725cb33a8 
Original ciphertext: f9cb02ad85b813df2b9d2a769eea9d3a
TASK: 9c8787e84b27140fa5c294cf0753d076f9cb02ad85b813df2b9d2a769eea9d3a

ALLAH HU AKBAR!!
I was a dumbass and I did the arithmetic operations on some garbage data here for some reason.
To change data in CBC you calculate the XOR between the current data and the wanted data, then you XOR it against the bytes in the IV block/cipher block.


lets script this shit.
23.11.26 20:28
```
from pwn import *

from Crypto.Util.strxor import strxor

  

# worker = process('/challenge/worker')

  
  

def get_cipher():

    with process('/challenge/dispatcher') as dispatcher:

        dispatcher.recvuntil(b"TASK: ")

        cipher = dispatcher.recvline().strip().decode()

    iv = cipher[:32]

    ciphertext = cipher[32:]

    return iv, ciphertext

  

def manipulate_cipher():

    iv, ciphertext = get_cipher()

    iv_bytes = bytes.fromhex(iv)

    diff = strxor(b"sleep", b"flag!")

    new_iv = strxor(iv_bytes[:5], diff) + iv_bytes[5:]

    result = "TASK: " + new_iv.hex() + ciphertext

    return result

  

result = manipulate_cipher()

io = process("/challenge/worker")

io.sendline(result.encode())

print(io.recvall(timeout=2).decode(errors="ignore"))
```


##### CBC Resizing
25.11.26 11:30
Worker:
```
hacker@cryptography~aes-cbc-resizing:~$ cat /challenge/worker 
#!/usr/bin/exec-suid -- /usr/bin/python3 -I

from Crypto.Cipher import AES
from Crypto.Util.Padding import unpad
from Crypto.Random import get_random_bytes

import time
import sys

key = open("/challenge/.key", "rb").read()

while line := sys.stdin.readline():
    if not line.startswith("TASK: "):
        continue
    data = bytes.fromhex(line.split()[1])
    iv, ciphertext = data[:16], data[16:]

    cipher = AES.new(key=key, mode=AES.MODE_CBC, iv=iv)
    try:
        plaintext = unpad(cipher.decrypt(ciphertext), cipher.block_size).decode('latin1')
    except ValueError as e:
        print("Error:", e)
        continue

    print(f"Hex of plaintext: {plaintext.encode('latin1').hex()}")
    print(f"Received command: {plaintext}")
    if plaintext == "sleep":
        print("Sleeping!")
        time.sleep(1)
    elif plaintext == "flag":
        print("Victory! Your flag:")
        print(open("/flag").read())
    else:
        print("Unknown command!")
```

Dispatcher:
```
hacker@cryptography~aes-cbc-resizing:~$ cat /challenge/dispatcher 
#!/usr/bin/exec-suid -- /usr/bin/python3 -I

import os

from Crypto.Cipher import AES
from Crypto.Util.Padding import pad
from Crypto.Random import get_random_bytes

key = open("/challenge/.key", "rb").read()
cipher = AES.new(key=key, mode=AES.MODE_CBC)
ciphertext = cipher.iv + cipher.encrypt(pad(b"sleep", cipher.block_size))

print(f"TASK: {ciphertext.hex()}")
```
Instead of flag! I need flag.
maybe Ill put a null byte at the end?
Doesn't seem to work.

```
from pwn import *

from Crypto.Util.strxor import strxor

  

# worker = process('/challenge/worker')

  
  

def get_cipher():

    with process('/challenge/dispatcher') as dispatcher:

        dispatcher.recvuntil(b"TASK: ")

        cipher = dispatcher.recvline().strip().decode()

    iv = cipher[:32]

    ciphertext = cipher[32:]

    return iv, ciphertext

  

def manipulate_cipher():

    iv, ciphertext = get_cipher()

    iv_bytes = bytes.fromhex(iv)

  

    orig   = b"sleep" + b"\x0b" * 11

    target = b"flag"  + b"\x0c" * 12

  

    diff = strxor(orig, target)

    new_iv = strxor(iv_bytes, diff)   # <-- all 16 bytes

  

    result = "TASK: " + new_iv.hex() + ciphertext

    return result

  

result = manipulate_cipher()

io = process("/challenge/worker")

io.sendline(result.encode())

print(io.recvall(timeout=2).decode(errors="ignore"))
```
We don't XOR only the first 5 bytes, we XOR 16 bytes including padding for each phrase then creating a nee IV!

##### CBC POA Partial Block
26.11.26 16:47
First, let's learn about CBC Padding Oracle Attack in general.

I used Deepseek, some youtube videos and [Padding Oracle Attack Visualization](https://paddingoracle.github.io/)
I'll play around and make sure I understand.

Dispatcher:
```
hacker@cryptography~aes-cbc-poa-partial-block:~$ cat /challenge/dispatcher 
#!/usr/bin/exec-suid -- /usr/bin/python3 -I

from Crypto.Cipher import AES
from Crypto.Util.Padding import pad

import sys

key = open("/challenge/.key", "rb").read()
cipher = AES.new(key=key, mode=AES.MODE_CBC)

if len(sys.argv) > 1 and sys.argv[1] == "pw":
    plaintext = open("/challenge/.pw", "rb").read().strip()
else:
    plaintext = b"sleep"

ciphertext = cipher.iv + cipher.encrypt(pad(plaintext, cipher.block_size))
print(f"TASK: {ciphertext.hex()}")
```

Worker:
```
hacker@cryptography~aes-cbc-poa-partial-block:~$ cat /challenge/worker
#!/usr/bin/exec-suid -- /usr/bin/python3 -I

from Crypto.Cipher import AES
from Crypto.Util.Padding import unpad
from Crypto.Random import get_random_bytes

import time
import sys

key = open("/challenge/.key", "rb").read()
pw = open("/challenge/.pw").read().strip()

print(f"The password is {len(pw)} bytes long!")

while line := sys.stdin.readline():
    if not line.startswith("TASK: "):
        continue
    data = bytes.fromhex(line.split()[1])
    iv, ciphertext = data[:16], data[16:]

    cipher = AES.new(key=key, mode=AES.MODE_CBC, iv=iv)
    try:
        plaintext = unpad(cipher.decrypt(ciphertext), cipher.block_size).decode('latin1')
    except ValueError as e:
        print("Error:", e)
        continue

    if plaintext == "sleep":
        print("Sleeping!")
        time.sleep(1)
    elif plaintext == pw:
        print("Correct! Use /challenge/redeem to redeem the password for the flag!")
    else:
        print("Unknown command!")
```

Redeem:
```
hacker@cryptography~aes-cbc-poa-partial-block:~$ cat /challenge/redeem 
#!/usr/bin/exec-suid -- /usr/bin/python3 -I

if input("Password? ").strip() == open("/challenge/.pw").read().strip():
    print("Victory! Your flag:")
    print(open("/flag").read())
```

Ok. We shall use the dispatcher code as our attack vector.

TASK: 76ed1e6c69e1b3875a55e87f9535335d82ff3bceec814a558eed133fc83d0e5e

29.11.26 11:51
So I understand the CBC POA. Lets solve these fucking levels.

its 14:00 rn. I am still debugging and trying to deal with false positives...

30.11.26 10:20 
Yesterday I spent something like 5 hours and I couldn't get anywhere useful with this fucking script.
I want to finish it today.

FUck it. I had enough. I gave it to deep seek.
Three fycking days and I cant fucking code this shit.
I hate feeling like that. Unable to code by myself. Its not that hard, I just don't know how to translate the logic to code. Maybe even my logic is tangled.
Even this stupid LLM can't give me a working version based on my code structure. Maybe it was that bad.

13:54
Valid crash out.
I ended up re writing again from scratch by hand. this is what I got so far, missing the last 2 bytes:

```
from pwn import *

from Crypto.Util.strxor import strxor

  

def get_cipher():

    io = process(['/challenge/dispatcher', 'pw'])

    io.recvuntil(b"TASK: ")

    full_cipher = io.recvline().strip().decode()

    iv = full_cipher[:32]

    cipher = full_cipher[32:]

    return iv, cipher

  

def xor_iv(iv: str, key: str) -> str:

  return xor(bytes.fromhex(iv), bytes.fromhex(key)).hex()

  

def int_to_hex(n: int):

    return f"{n:02x}"

  

def flip_bit(hex_str: str) -> str:

    clean = hex_str.removeprefix("0x")

    num = int(clean, 16)

    mask = (1 << (len(clean) * 4)) - 1

    return f"{num ^ mask:0{len(clean)}x}"

  

def crack_cipher():

    io = process("/challenge/worker")

    io.recvline()

    iv, cipher = get_cipher()

    original_iv = iv

    padding = 1

    decrypted_block = ""

    bitch_block = ""

    while (padding < 18):

        for n in range(256):

            try_block = f"TASK: {iv[:-padding*2]}{int_to_hex(n)}{bitch_block}{cipher}"

            io.sendline(try_block.encode())

            resp = io.recvline(timeout=10).strip().decode()

            print(resp)

            if (resp == "Correct! Use /challenge/redeem to redeem the password for the flag!"):

                print(try_block)

                print(f"{int_to_hex(n)} is the bit!")

                decrypted_block =  xor_iv(int_to_hex(n), int_to_hex(padding)) + decrypted_block

                padding += 1

                bitch_block = xor_iv(decrypted_block, int_to_hex(padding))

                print(f"decrypted_block: {decrypted_block}")

                print(f"bitch_block: {bitch_block}")

                print(f"padding: {padding}")

            if (resp == "Unknown command!"):

                try_block = f"TASK: {iv[:-(padding*2 + 2)]}{flip_bit(int_to_hex(n))}{int_to_hex(n)}{bitch_block}{cipher}"

                io.sendline(try_block.encode())

                resp = io.recvline(timeout=10).strip().decode()

                if (resp == "Unknown command!"):

                    print(try_block)

                    print(f"{int_to_hex(n)} is the bit!")

                    decrypted_block =  xor_iv(int_to_hex(n), int_to_hex(padding)) + decrypted_block

                    padding += 1

                    bitch_block = xor_iv(decrypted_block, int_to_hex(padding))

                    print(f"decrypted_block: {decrypted_block}")

                    print(f"bitch_block: {bitch_block}")

                    print(f"padding: {padding}")

  

crack_cipher()
```

1.12.26 10:18 I am on the bus for an hour and I finished it.
Code is mega ugly.

```
from pwn import *

from Crypto.Util.strxor import strxor

  
  

def get_cipher():

  io = process(['/challenge/dispatcher', 'pw'])

  io.recvuntil(b"TASK: ")

  full_cipher = io.recvline().strip().decode()

  iv = full_cipher[:32]

  cipher = full_cipher[32:]

  return iv, cipher

  
  

def xor_iv(iv: str, key: str) -> str:

 return xor(bytes.fromhex(iv), bytes.fromhex(key)).hex()

  

def int_to_hex(n: int):

  return f"{n:02x}"

  

def flip_bit(hex_str: str) -> str:

  clean = hex_str.removeprefix("0x")

  num = int(clean, 16)

  mask = (1 << (len(clean) * 4)) - 1

  return f"{num ^ mask:0{len(clean)}x}"

  

def crack_cipher():

  io = process("/challenge/worker")

  io.recvline()

  iv, cipher = get_cipher()

  padding = 1

  decrypted_block = ""

  bitch_block = ""

  while (padding <= 16):

    for n in range(256):

        if (padding == 16):

            try_block = f"TASK: {iv[:-padding*2]}{int_to_hex(n)}{bitch_block}{cipher}"

            io.sendline(try_block.encode())

            resp = io.recvline(timeout=10).strip().decode()

            if (resp == "Unknown command!"):

                # print(try_block)

                # print(f"{int_to_hex(n)} is the bit!")

                decrypted_block = xor_iv(int_to_hex(n), int_to_hex(padding)) + decrypted_block

                padding += 1

                bitch_block = xor_iv(decrypted_block, int_to_hex(padding))

                # print(f"decrypted_block: {decrypted_block}")

                # print(f"bitch_block: {bitch_block}")

                # print(f"padding: {padding}")

                break

  
  

        try_block = f"TASK: {iv[:-padding*2]}{int_to_hex(n)}{bitch_block}{cipher}"

        io.sendline(try_block.encode())

        resp = io.recvline(timeout=10).strip().decode()

        #   print(resp)

        if (resp == "Correct! Use /challenge/redeem to redeem the password for the flag!"):

            try_block = f"TASK: {iv[:-(padding*2 + 2)]}{flip_bit(int_to_hex(n))}{int_to_hex(n)}{bitch_block}{cipher}"

            io.sendline(try_block.encode())

            resp = io.recvline(timeout=10).strip().decode()

            if (resp == "Unknown command!"):

                # print(try_block)

                # print(f"{int_to_hex(n)} is the bit!")

                decrypted_block = xor_iv(int_to_hex(n), int_to_hex(padding)) + decrypted_block

                padding += 1

                bitch_block = xor_iv(decrypted_block, int_to_hex(padding))

                # print(f"decrypted_block: {decrypted_block}")

                # print(f"bitch_block: {bitch_block}")

                # print(f"padding: {padding}")

                break

        if (resp == "Unknown command!"):

            try_block = f"TASK: {iv[:-(padding*2 + 2)]}{flip_bit(int_to_hex(n))}{int_to_hex(n)}{bitch_block}{cipher}"

            io.sendline(try_block.encode())

            resp = io.recvline(timeout=10).strip().decode()

            if (resp == "Unknown command!"):

                # print(try_block)

                # print(f"{int_to_hex(n)} is the bit!")

                decrypted_block = xor_iv(int_to_hex(n), int_to_hex(padding)) + decrypted_block

                padding += 1

                bitch_block = xor_iv(decrypted_block, int_to_hex(padding))

                # print(f"decrypted_block: {decrypted_block}")

                # print(f"bitch_block: {bitch_block}")

                # print(f"padding: {padding}")

                break

  

  return iv, decrypted_block

  
  

def submit_password():

    iv, intermediate_block = crack_cipher()

    plaintext = xor_iv(intermediate_block, iv)

    bytes_plaintext = bytes.fromhex(plaintext)

    pad_len = bytes_plaintext[-1]

    unpadded_bytes_plaintext = bytes_plaintext[:-pad_len]

    io = process("/challenge/redeem")

    io.sendline(unpadded_bytes_plaintext)

    resp = io.recvall(timeout=10).strip().decode()

    print(resp)

submit_password()
```

##### CBC POA Full Block
My previous solution should work since I didn't care for the padding, but it's not working atm.
Maybe it has something to do with get_cipher().

Dispatcher:
```
hacker@cryptography~aes-cbc-poa-full-block:~$allenge/dispatcher 
#!/usr/bin/exec-suid -- /usr/bin/python3 -I

from Crypto.Cipher import AES
from Crypto.Util.Padding import pad

import sys

key = open("/challenge/.key", "rb").read()
cipher = AES.new(key=key, mode=AES.MODE_CBC)

if len(sys.argv) > 1 and sys.argv[1] == "pw":
    plaintext = open("/challenge/.pw", "rb").read().strip()
else:
    plaintext = b"sleep"

ciphertext = cipher.iv + cipher.encrypt(pad(plaintext, cipher.block_size))
print(f"TASK: {ciphertext.hex()}")
```
So far, its the exact same.
Found the bug. Since the final data has no padding, my previous function returned null data. I added a safe padding function.
Next up, making it multi-block supported. I'll clean up the code a bit and just make it run continuously. Almost missed my train! 

```
from pwn import *

from Crypto.Util.strxor import strxor

  
  

def get_cipher():

  io = process(['/challenge/dispatcher', 'pw'])

  io.recvuntil(b"TASK: ")

  full_cipher = io.recvline().strip().decode()

  iv = full_cipher[:32]

  cipher = full_cipher[32:64]

  return iv, cipher

  
  

def xor_iv(iv: str, key: str) -> str:

 return xor(bytes.fromhex(iv), bytes.fromhex(key)).hex()

  

def int_to_hex(n: int):

  return f"{n:02x}"

  

def flip_bit(hex_str: str) -> str:

  clean = hex_str.removeprefix("0x")

  num = int(clean, 16)

  mask = (1 << (len(clean) * 4)) - 1

  return f"{num ^ mask:0{len(clean)}x}"

  

def safe_unpad(data: bytes, block_size: int = 16) -> bytes:

    if not data:

        return data

    pad_len = data[-1]

    if 1 <= pad_len <= block_size and data[-pad_len:] == bytes([pad_len]) * pad_len:

        return data[:-pad_len]

    return data

  

def crack_cipher():

  io = process("/challenge/worker")

  io.recvline()

  iv, cipher = get_cipher()

  padding = 1

  decrypted_block = ""

  bitch_block = ""

  while (padding <= 16):

    for n in range(256):

        if (padding == 16):

            try_block = f"TASK: {iv[:-padding*2]}{int_to_hex(n)}{bitch_block}{cipher}"

            io.sendline(try_block.encode())

            resp = io.recvline(timeout=10).strip().decode()

            if (resp == "Unknown command!"):

                print(try_block)

                print(f"{int_to_hex(n)} is the bit!")

                decrypted_block = xor_iv(int_to_hex(n), int_to_hex(padding)) + decrypted_block

                padding += 1

                bitch_block = xor_iv(decrypted_block, int_to_hex(padding))

                print(f"decrypted_block: {decrypted_block}")

                print(f"bitch_block: {bitch_block}")

                print(f"padding: {padding}")

                break

  
  

        try_block = f"TASK: {iv[:-padding*2]}{int_to_hex(n)}{bitch_block}{cipher}"

        io.sendline(try_block.encode())

        resp = io.recvline(timeout=10).strip().decode()

        #   print(resp)

        if (resp == "Correct! Use /challenge/redeem to redeem the password for the flag!"):

            try_block = f"TASK: {iv[:-(padding*2 + 2)]}{flip_bit(int_to_hex(n))}{int_to_hex(n)}{bitch_block}{cipher}"

            io.sendline(try_block.encode())

            resp = io.recvline(timeout=10).strip().decode()

            if (resp == "Unknown command!"):

                print(try_block)

                print(f"{int_to_hex(n)} is the bit!")

                decrypted_block = xor_iv(int_to_hex(n), int_to_hex(padding)) + decrypted_block

                padding += 1

                bitch_block = xor_iv(decrypted_block, int_to_hex(padding))

                print(f"decrypted_block: {decrypted_block}")

                print(f"bitch_block: {bitch_block}")

                print(f"padding: {padding}")

                break

        if (resp == "Unknown command!"):

            try_block = f"TASK: {iv[:-(padding*2 + 2)]}{flip_bit(int_to_hex(n))}{int_to_hex(n)}{bitch_block}{cipher}"

            io.sendline(try_block.encode())

            resp = io.recvline(timeout=10).strip().decode()

            if (resp == "Unknown command!"):

                print(try_block)

                print(f"{int_to_hex(n)} is the bit!")

                decrypted_block = xor_iv(int_to_hex(n), int_to_hex(padding)) + decrypted_block

                padding += 1

                bitch_block = xor_iv(decrypted_block, int_to_hex(padding))

                print(f"decrypted_block: {decrypted_block}")

                print(f"bitch_block: {bitch_block}")

                print(f"padding: {padding}")

                break

  

  return iv, decrypted_block

  
  

def submit_password():

    iv, intermediate_block = crack_cipher()

    plaintext = xor_iv(intermediate_block, iv)

    bytes_plaintext = safe_unpad(bytes.fromhex(plaintext))

    print(bytes_plaintext)

  

    io = process("/challenge/redeem")

    io.sendline(bytes_plaintext)

    resp = io.recvall(timeout=10).strip().decode()

    print(resp)

submit_password()
```

##### CBC POA Multi Block
No redeem this time, the flag gets encrypted.
Shouldn't be a problem.

Dispatcher:
```
hacker@cryptography~aes-cbc-poa-multi-block:~$ cat /challenge/dispatcher 
#!/usr/bin/exec-suid -- /usr/bin/python3 -I

from Crypto.Cipher import AES
from Crypto.Util.Padding import pad

import sys

key = open("/challenge/.key", "rb").read()
cipher = AES.new(key=key, mode=AES.MODE_CBC)

if len(sys.argv) > 1 and sys.argv[1] == "flag":
    plaintext = open("/flag", "rb").read().strip()
else:
    plaintext = b"sleep"

ciphertext = cipher.iv + cipher.encrypt(pad(plaintext, cipher.block_size))
print(f"TASK: {ciphertext.hex()}")
```

Worker:
```
hacker@cryptography~aes-cbc-poa-multi-block:~$ cat /challenge/worker 
#!/usr/bin/exec-suid -- /usr/bin/python3 -I

from Crypto.Cipher import AES
from Crypto.Util.Padding import unpad
from Crypto.Random import get_random_bytes

import time
import sys

key = open("/challenge/.key", "rb").read()

while line := sys.stdin.readline():
    if not line.startswith("TASK: "):
        continue
    data = bytes.fromhex(line.split()[1])
    iv, ciphertext = data[:16], data[16:]

    cipher = AES.new(key=key, mode=AES.MODE_CBC, iv=iv)
    try:
        plaintext = unpad(cipher.decrypt(ciphertext), cipher.block_size).decode('latin1')
    except ValueError as e:
        print("Error:", e)
        continue

    if plaintext == "sleep":
        print("Sleeping!")
        time.sleep(1)
    else:
        print("Unknown command!")
```

I am thinking about slicing each 32 bytes and appending to a list, then iterating from the start to the end.

full script (Yes an LLM helped with printing debugging...)

```
from pwn import *

  
  

def get_cipher():

  io = process(['/challenge/dispatcher', 'flag'])

  raw = io.recvall(timeout=5).decode(errors="ignore")

  io.close()

  for line in raw.splitlines():

      if "TASK:" in line:

          return line.split("TASK:")[1].strip()

  raise ValueError(f"TASK: not found in output: {raw!r}")

  
  

def xor_iv(iv: str, key: str) -> str:

  return xor(bytes.fromhex(iv), bytes.fromhex(key)).hex()

  
  

def int_to_hex(n: int) -> str:

  return f"{n:02x}"

  
  

def flip_bit(hex_str: str) -> str:

  clean = hex_str.removeprefix("0x")

  num = int(clean, 16)

  mask = (1 << (len(clean) * 4)) - 1

  return f"{num ^ mask:0{len(clean)}x}"

  
  

def safe_unpad(data: bytes, block_size: int = 16) -> bytes:

  if not data:

      return data

  pad_len = data[-1]

  if 1 <= pad_len <= block_size and data[-pad_len:] == bytes([pad_len]) * pad_len:

      return data[:-pad_len]

  return data

  
  

def crack_cipher(io, iv: str, cipher: str) -> str:

  padding = 1

  decrypted_block = ""

  bitch_block = ""

  UNKNOWN = "Unknown command!"

  CORRECT = "Correct! Use /challenge/redeem to redeem the password for the flag!"

  VALID = (UNKNOWN, CORRECT)

  

  while padding <= 16:

      for n in range(256):

          guess_hex = int_to_hex(n)

          if padding == 16:

              try_block = f"TASK: {guess_hex}{bitch_block}{cipher}"

              io.sendline(try_block.encode())

              resp = io.recvline(timeout=10).strip().decode()

              valid = resp in VALID

          else:

              try_block = f"TASK: {iv[:-padding*2]}{guess_hex}{bitch_block}{cipher}"

              io.sendline(try_block.encode())

              resp = io.recvline(timeout=10).strip().decode()

              valid = False

              if resp in VALID:

                  prev_byte = iv[-(padding*2 + 2):-padding*2]

                  verify_block = f"TASK: {iv[:-(padding*2 + 2)]}{flip_bit(prev_byte)}{guess_hex}{bitch_block}{cipher}"

                  io.sendline(verify_block.encode())

                  resp2 = io.recvline(timeout=10).strip().decode()

                  valid = resp2 in VALID

  

          if valid:

              decrypted_block = xor_iv(guess_hex, int_to_hex(padding)) + decrypted_block

              padding += 1

              bitch_block = xor_iv(decrypted_block, int_to_hex(padding) * (padding - 1))

              print(f"[+] Byte {17 - padding}: {decrypted_block}")

              break

  

  return decrypted_block

  
  

def submit_password():

  full_cipher = get_cipher()

  blocks = [full_cipher[i:i+32] for i in range(0, len(full_cipher), 32)]

  full_plaintext = b""

  print(blocks)

  

  io = process("/challenge/worker")

  io.recvline(timeout=1)

  

  for i in range(1, len(blocks)):

      prev_cipher_block = blocks[i - 1]

      target_cipher_block = blocks[i]

      intermediate = crack_cipher(io, prev_cipher_block, target_cipher_block)

      plaintext_block = bytes.fromhex(xor_iv(intermediate, prev_cipher_block))

      full_plaintext += plaintext_block

  

  io.close()

  full_plaintext = safe_unpad(full_plaintext)

  print(full_plaintext)

  
  

submit_password()
```

##### CBC Encrypt
3.12.26 18:10
Wat da hell. I am so close at finishing this CBC AES crap.

TASK: 992f3b7dde267fd99014cc96919ba448446fef6025808c513b8d7faa001c76d4
This one says sleep.
We need it to say:
`please give me the flag, kind worker process!`

I am thinking on how exactly how tf I can encrypt data, but it actually makes sense that it's possible.

992f3b7dde267fd99014cc96919ba448 = IV
446fef6025808c513b8d7faa001c76d4 = sleep+padding

so I need 45/16 = 3 blocks of data plus an iv so a total of 4 blocks.

Each time I oracle a block against the previous one as an IV and if padding is correct then I found the byte.
Instead of decryption and building blocks from it I test known bytes against an oracle and save build blocks from them? I should watch a video on that.

5.12.26 11:45
Finished CBC POA encrypt. We use the padding oracle to forge an IV for the last block and start byte by byte encrypting our message from there. 
```
from pwn import *

import os

from Crypto.Util.Padding import pad

  
  

# def get_cipher():

#   io = process(['/challenge/dispatcher', 'flag'])

#   raw = io.recvall(timeout=5).decode(errors="ignore")

#   io.close()

#   for line in raw.splitlines():

#       if "TASK:" in line:

#           return line.split("TASK:")[1].strip()

#   raise ValueError(f"TASK: not found in output: {raw!r}")

  
  

def xor_iv(iv: str, key: str) -> str:

  return xor(bytes.fromhex(iv), bytes.fromhex(key)).hex()

  
  

def int_to_hex(n: int) -> str:

  return f"{n:02x}"

  
  

def flip_bit(hex_str: str) -> str:

  clean = hex_str.removeprefix("0x")

  num = int(clean, 16)

  mask = (1 << (len(clean) * 4)) - 1

  return f"{num ^ mask:0{len(clean)}x}"

  
  

def safe_unpad(data: bytes, block_size: int = 16) -> bytes:

  if not data:

      return data

  pad_len = data[-1]

  if 1 <= pad_len <= block_size and data[-pad_len:] == bytes([pad_len]) * pad_len:

      return data[:-pad_len]

  return data

  
  

def crack_cipher(io, iv: str, cipher: str) -> str:

  padding = 1

  decrypted_block = ""

  bitch_block = ""

  UNKNOWN = "Unknown command!"

  CORRECT = "Correct! Use /challenge/redeem to redeem the password for the flag!"

  VALID = (UNKNOWN, CORRECT)

  

  while padding <= 16:

      for n in range(256):

          guess_hex = int_to_hex(n)

          if padding == 16:

              try_block = f"TASK: {guess_hex}{bitch_block}{cipher}"

              io.sendline(try_block.encode())

              resp = io.recvline(timeout=10).strip().decode()

              valid = resp in VALID

          else:

              try_block = f"TASK: {iv[:-padding*2]}{guess_hex}{bitch_block}{cipher}"

              io.sendline(try_block.encode())

              resp = io.recvline(timeout=10).strip().decode()

              valid = False

              if resp in VALID:

                  prev_byte = iv[-(padding*2 + 2):-padding*2]

                  verify_block = f"TASK: {iv[:-(padding*2 + 2)]}{flip_bit(prev_byte)}{guess_hex}{bitch_block}{cipher}"

                  io.sendline(verify_block.encode())

                  resp2 = io.recvline(timeout=10).strip().decode()

                  valid = resp2 in VALID

  

          if valid:

              decrypted_block = xor_iv(guess_hex, int_to_hex(padding)) + decrypted_block

              padding += 1

              bitch_block = xor_iv(decrypted_block, int_to_hex(padding) * (padding - 1))

              print(f"[+] Byte {17 - padding}: {decrypted_block}")

              break

  

  return decrypted_block

  
  

def submit_password():

    io = process("/challenge/worker")

    io.recvline(timeout=1)

    padded = pad(b"please give me the flag, kind worker process!", 16)

    p_blocks = [padded[i:i+16].hex() for i in range(0, len(padded), 16)]

  

    curr_c = os.urandom(16).hex()

    forged_blocks = [curr_c]

  

    for p_block in reversed(p_blocks):

        intermediate = crack_cipher(io, os.urandom(16).hex(), curr_c)

        prev_c = xor_iv(intermediate, p_block)

        forged_blocks.insert(0, prev_c)

        curr_c = prev_c

  

    final_payload_hex = "".join(forged_blocks)

    print(f"[*] Forged hex payload: {final_payload_hex}")

  

    io.sendline(f"TASK: {final_payload_hex}".encode())

    print(io.recvall(timeout=2).decode())

    io.close()

  
  

submit_password()
```

Man I hated this subject.
I started Crypto a month ago! I also started working so that is also time consuming.

##### Key Exchange
Discrete logarithmic.
||
Diffie Hellman Key Exchange.

##### Asymmetric Encryption
RSA s = Shamir? JEW????

lol the video talk about Prime Factorization. Quite relevant today with all the scare from Elon Musty.
He talks about how RSA works but honestly I don't 100% understand but I realize it's not that important.
ALL THIS FUCKING MATH!!!
I jut wanted to hek...

##### DHKE
```
hacker@cryptography~dhke:~$ cat /challenge/run 
#!/usr/bin/exec-suid -- /usr/bin/python3 -I

import sys
from Crypto.Random.random import getrandbits

# 2048-bit MODP Group from RFC3526
p = int.from_bytes(bytes.fromhex(
    "FFFFFFFF FFFFFFFF C90FDAA2 2168C234 C4C6628B 80DC1CD1 "
    "29024E08 8A67CC74 020BBEA6 3B139B22 514A0879 8E3404DD "
    "EF9519B3 CD3A431B 302B0A6D F25F1437 4FE1356D 6D51C245 "
    "E485B576 625E7EC6 F44C42E9 A637ED6B 0BFF5CB6 F406B7ED "
    "EE386BFB 5A899FA5 AE9F2411 7C4B1FE6 49286651 ECE45B3D "
    "C2007CB8 A163BF05 98DA4836 1C55D39A 69163FA8 FD24CF5F "
    "83655D23 DCA3AD96 1C62F356 208552BB 9ED52907 7096966D "
    "670C354E 4ABC9804 F1746C08 CA18217C 32905E46 2E36CE3B "
    "E39E772C 180E8603 9B2783A2 EC07A28F B5C55DF0 6F4C52C9 "
    "DE2BCBF6 95581718 3995497C EA956AE5 15D22618 98FA0510 "
    "15728E5A 8AACAA68 FFFFFFFF FFFFFFFF"
), "big")
g = 2
print(f"p = {p:#x}")
print(f"g = {g:#x}")

a = getrandbits(2048)
A = pow(g, a, p)
print(f"A = {A:#x}")

try:
    B = int(input("B? "), 16)
except ValueError:
    print("Invalid B value (not a hex number)", file=sys.stderr)
    sys.exit(1)
if B <= 2**1024:
    print("Invalid B value (B <= 2**1024)", file=sys.stderr)
    sys.exit(1)

s = pow(B, a, p)
try:
    if int(input("s? "), 16) == s:
        print("Correct! Here is your flag:")
        print(open("/flag").read())
    else:
        print("Incorrect... Should have been:", file=sys.stderr)
        print(f"s = {s:#x}")
except ValueError:
    print("Invalid s value (not a hex number)", file=sys.stderr)
    sys.exit(1)
```


```
import secrets

from pwn import *

  

io = process("/challenge/run")

  

io.recvuntil(b"p = ")

p =  io.recvline(drop=True).decode().strip()

io.recvuntil(b"g = ")

g =  io.recvline(drop=True).decode().strip()

io.recvuntil(b"A = ")

A =  io.recvline(drop=True).decode().strip()

  

# Pick your own random private key b

p_int = int(p, 16)

g_int = int(g, 16)

A_int = int(A, 16)

b_int = secrets.randbelow(p_int - 2) + 2

  

# # Calculate B and the shared secret s

  

B_int = pow(g_int, b_int, p_int)

B = format(B_int, 'x')

s_int = pow(A_int, b_int, p_int)

s = format(s_int, 'x')

  

io.sendline(B.encode())

print(io.recvuntil(b"s = ", timeout=2).decode(errors="ignore"))

io.sendline(s.encode())

print(io.recvall(timeout=2).decode(errors="ignore"))
```
Ugly code!
Its 13:45 now though I took a break.

6.12.26 17:23

So, from what I understand, DHKE is a way to exchange a secret, while RSA is an encryption protocol. DHKE uses modulus math and RSA uses factorizations of huge prime numbers.
In DHKE I pick a secret and so is the partner, then we create a public key and a private one? How does it happen with RSA?

OK. DHKE:
We agree on a large prime and a generator. Then each of us creates a secret A or B.
A = g pow a mod p
B = g pow b mod p
with that we can arrive at:
$s = B^a \bmod p = A^b \bmod p = g^{ab} \bmod p$.
That can be used to create a key.

RSA:
Reciever does:
n = p * q
$\phi(n) = (p - 1)(q - 1)$
e = 65537
$(e \times d) \equiv 1 \pmod{\phi(n)}$
- **Public Key:** $(n, e)$ — published openly.
    
- **Private Key:** $(n, d)$ (plus $p, q$) — kept secret by the receiver.

#### 2. Encryption (Done by the Sender)

To send a secret integer $m$ (where $m$ is less than $n$) to the receiver, the sender uses the receiver's public key $(n, e)$:

$$c = m^e \bmod n$$

#### 3. Decryption (Done by the Receiver)

The receiver raises the ciphertext $c$ to their private exponent $d$:

$$m = c^d \bmod n$$

Because $(m^e)^d = m^{ed} \equiv m \pmod n$, raising to $d$ cleanly undoes raising to $e$ and recovers the original message $m$.


Yeah. Something like that.

##### DHKE - AES
```
hacker@cryptography~dhke-to-aes:~$ cat /challenge/run 
#!/usr/bin/exec-suid -- /usr/bin/python3 -I

import sys
from Crypto.Cipher import AES
from Crypto.Util.Padding import pad
from Crypto.Random.random import getrandbits

flag = open("/flag", "rb").read()
assert len(flag) <= 256

# 2048-bit MODP Group from RFC3526
p = int.from_bytes(bytes.fromhex(
    "FFFFFFFF FFFFFFFF C90FDAA2 2168C234 C4C6628B 80DC1CD1 "
    "29024E08 8A67CC74 020BBEA6 3B139B22 514A0879 8E3404DD "
    "EF9519B3 CD3A431B 302B0A6D F25F1437 4FE1356D 6D51C245 "
    "E485B576 625E7EC6 F44C42E9 A637ED6B 0BFF5CB6 F406B7ED "
    "EE386BFB 5A899FA5 AE9F2411 7C4B1FE6 49286651 ECE45B3D "
    "C2007CB8 A163BF05 98DA4836 1C55D39A 69163FA8 FD24CF5F "
    "83655D23 DCA3AD96 1C62F356 208552BB 9ED52907 7096966D "
    "670C354E 4ABC9804 F1746C08 CA18217C 32905E46 2E36CE3B "
    "E39E772C 180E8603 9B2783A2 EC07A28F B5C55DF0 6F4C52C9 "
    "DE2BCBF6 95581718 3995497C EA956AE5 15D22618 98FA0510 "
    "15728E5A 8AACAA68 FFFFFFFF FFFFFFFF"
), "big")
g = 2
print(f"p = {p:#x}")
print(f"g = {g:#x}")

a = getrandbits(2048)
A = pow(g, a, p)
print(f"A = {A:#x}")

try:
    B = int(input("B? "), 16)
except ValueError:
    print("Invalid B value (not a hex number)", file=sys.stderr)
    sys.exit(1)
if B <= 2**1024:
    print("Invalid B value (B <= 2**1024)", file=sys.stderr)
    sys.exit(1)

s = pow(B, a, p)
key = s.to_bytes(256, "little")[:16]

# friendship ended with DHKE, AES is my new best friend
cipher = AES.new(key=key, mode=AES.MODE_CBC)
flag = open("/flag", "rb").read()
ciphertext = cipher.iv + cipher.encrypt(pad(flag, cipher.block_size))
print(f"Flag Ciphertext (hex): {ciphertext.hex()}")
```

I control B. Key is s. All we must do is calculate a B and then we know s and we can decrypt the secret and get the flag.

Really I can use any value I want, I might as well use A for that matter. Then I know s and then I can decrypt. Piece of cake. Maybe I should use a random value just to "do it the right way"?

```
from pwn import *

import sys

from Crypto.Cipher import AES

from Crypto.Util.Padding import pad

from Crypto.Util.Padding import unpad

from Crypto.Random.random import getrandbits

  

io = process("/challenge/run")

  

b_int = getrandbits(2048)

  

io.recvuntil(b"p = ")

p =  io.recvline(drop=True).decode().strip()

io.recvuntil(b"g = ")

g =  io.recvline(drop=True).decode().strip()

io.recvuntil(b"A = ")

A =  io.recvline(drop=True).decode().strip()

  

p_int = int(p, 16)

g_int =int(g, 16)

A_int =int(A, 16)

  

B_int = pow(g_int, b_int, p_int)

B = format(B_int, 'x')

s_int = pow(A_int, b_int, p_int)

s = format(s_int, 'x')

io.sendline(B.encode())

  

io.recvuntil(b"Flag Ciphertext (hex): ")

ciphertext = io.recvline(drop=True).decode().strip()

print(f"Ciphertext: {ciphertext}")

  

raw = bytes.fromhex(ciphertext)

key = s_int.to_bytes(256, "little")[:16]

  

cipher = AES.new(key, AES.MODE_CBC, iv=raw[:16])

print(unpad(cipher.decrypt(raw[16:]), 16).decode("utf-8"))

io.close()
```

##### RSA
```
hacker@cryptography~rsa-1:~$ cat /challenge/run 
#!/usr/bin/exec-suid -- /usr/bin/python3 -I

from Crypto.PublicKey import RSA

flag = open("/flag", "rb").read()
assert len(flag) <= 256

key = RSA.generate(2048)
print(f"(public)  n = {key.n:#x}")
print(f"(public)  e = {key.e:#x}")
print(f"(private) d = {key.d:#x}")

ciphertext = pow(int.from_bytes(flag, "little"), key.e, key.n).to_bytes(256, "little")
print(f"Flag Ciphertext (hex): {ciphertext.hex()}")
```

```
from Crypto.PublicKey import RSA

from pwn import *

  

io = process("/challenge/run")

  

io.recvuntil(b"(public)  n = ")

n =  io.recvline(drop=True).decode().strip()

io.recvuntil(b"(public)  e = ")

e =  io.recvline(drop=True).decode().strip()

io.recvuntil(b"(private) d = ")

d =  io.recvline(drop=True).decode().strip()

io.recvuntil(b"Flag Ciphertext (hex): ")

c = io.recvline(drop=True).decode().strip()

  

n_int = int(n, 16)

e_int =int(e, 16)

d_int =int(d, 16)

c_int = int.from_bytes(bytes.fromhex(c), "little")

  

m_int = pow(c_int, d_int, n_int)

  

plaintext = m_int.to_bytes(256, "little").rstrip(b"\x00")

print(plaintext.decode())
```

##### RSA 2
```
hacker@cryptography~rsa-2:~$ cat /challenge/run 
#!/usr/bin/exec-suid -- /usr/bin/python3 -I

from Crypto.PublicKey import RSA

flag = open("/flag", "rb").read()
assert len(flag) <= 256

key = RSA.generate(2048)
print(f"e = {key.e:#x}")
print(f"p = {key.p:#x}")
print(f"q = {key.q:#x}")

ciphertext = pow(int.from_bytes(flag, "little"), key.e, key.n).to_bytes(256, "little")
print(f"Flag Ciphertext (hex): {ciphertext.hex()}")
```

We have e, p and q.
n = p * q
m = pow(c, d, n)
```
n = p * q
phi = (p - 1) * (q - 1)
d = pow(e, -1, phi)
```
We have d.

```
from Crypto.PublicKey import RSA

from pwn import *

  

io = process("/challenge/run")

  

io.recvuntil(b"e = ")

e =  io.recvline(drop=True).decode().strip()

io.recvuntil(b"p = ")

p =  io.recvline(drop=True).decode().strip()

io.recvuntil(b"q = ")

q =  io.recvline(drop=True).decode().strip()

io.recvuntil(b"Flag Ciphertext (hex): ")

c = io.recvline(drop=True).decode().strip()

  

e_int =int(e, 16)

p_int = int(p, 16)

q_int =int(q, 16)

c_int = int.from_bytes(bytes.fromhex(c), "little")

  

n_int = p_int * q_int

phi = (p_int - 1) * (q_int - 1)

d_int = pow(e_int, -1, phi)

  

m_int = pow(c_int, d_int, n_int)

  

plaintext = m_int.to_bytes(256, "little").rstrip(b"\x00")

print(plaintext.decode())
```

##### RSA 3
WTF

```
from pwn import *

  

io = process("/challenge/run")

  

io.recvuntil(b"e: ")

e = int(io.recvline().strip(), 16)

io.recvuntil(b"d: ")

d = int(io.recvline().strip(), 16)

io.recvuntil(b"n: ")

n = int(io.recvline().strip(), 16)

io.recvuntil(b"challenge: ")

c = int(io.recvline().strip(), 16)

  

response = pow(c, d, n)

  

io.recvuntil(b"response: ")

io.sendline(hex(response).encode())

io.interactive()
```

##### RSA 4
I need to provide the public key.
```
def level12():
    """
    In this challenge you will complete an RSA challenge-response.
    You will provide the public key.
    """
    e = input_hex("e")
    n = input_hex("n")

    if not (e > 2):
        print("Invalid e value (e > 2)", file=sys.stderr)
        exit(1)

    if not (2**512 < n < 2**1024):
        print("Invalid n value (2**512 < n < 2**1024)", file=sys.stderr)
        exit(1)

    challenge = int.from_bytes(get_random_bytes(64), "little")
    show_hex("challenge", challenge)

    response = input_hex("response")
    if pow(response, e, n) == challenge:
        ciphertext = pow(int.from_bytes(flag, "little"), e, n).to_bytes(256, "little")
        show_b64("secret ciphertext", ciphertext)

```

I will use a weak n.
RSA-160!

```
from pwn import *

from Crypto.Random.random import getrandbits

  

io = process("/challenge/run")

  

e = 65537

p = 45427892858481394071686190649738831656137145778469793250959984709250004157335359

q = 47388090603832016196633832303788951973268922921040957944741354648812028493909367

n = p * q

  

io.recvuntil(b"e: ")

io.sendline(hex(e)[2:].encode())  # Sends b"10001" (or use hex(e).encode() for b"0x10001")

  

io.recvuntil(b"n: ")

io.sendline(hex(n)[2:].encode())  # Strips the "0x" prefix and converts to ASCII bytes

  

io.recvuntil(b"challenge: ")

c = int(io.recvline().strip(), 16)

  

phi = (p - 1) * (q - 1)

d = pow(e, -1, phi)

  

response = pow(c, d, n)

  

io.recvuntil(b"response: ")

io.sendline(hex(response).encode())

  

io.recvuntil(b"secret ciphertext (b64): ")

b64_ct = io.recvline().strip()

ct = int.from_bytes(base64.b64decode(b64_ct), "little")

  

m = pow(ct, d, n)

flag = m.to_bytes((m.bit_length() + 7) // 8, "little").decode().strip()

print(f"Flag: {flag}")
```

##### RSA Signatures
7.12.26 10:20
What the fuck?

Dispatcher:
```
hacker@cryptography~rsa-signatures:~$ cat /challenge/dispatcher 
#!/usr/bin/exec-suid -- /usr/bin/python3 -I

import sys

from base64 import b64encode, b64decode

n = int(open("/challenge/key-n").read(), 16)
d = int(open("/challenge/key-d").read(), 16)

if len(sys.argv) < 2:
    print(f"Usage: {sys.argv[0]} [command-b64]")
    sys.exit(1)

command = b64decode(sys.argv[1].strip("\0"))

if b"flag" in command:
    print(f"Command contains 'flag'")
    sys.exit(1)

signature = pow(int.from_bytes(command, "little"), d, n).to_bytes(256, "little")
print(f"Signed command (b64): {b64encode(signature).decode()}")
```

Worker:
```
hacker@cryptography~rsa-signatures:~$ cat /challenge/worker 
#!/usr/bin/exec-suid -- /usr/bin/python3 -I

import sys

from base64 import b64decode

n = int(open("/challenge/key-n").read(), 16)
e = int(open("/challenge/key-e").read(), 16)

if len(sys.argv) < 2:
    print(f"Usage: {sys.argv[0]} [signature-b64]")
    sys.exit(1)

signature = b64decode(sys.argv[1])
c = int.from_bytes(signature, "little")
assert c < n, "Message too big!"
command = pow(c, e, n).to_bytes(256, "little").rstrip(b"\x00")

print(f"Received signed command: {command}")
if command == b"flag":
    print(open("/flag").read())
```

n:
cat /challenge/key-n 
```
0xa95a0d01fd38fee91f31bb2dadd732605bfe47d694aa9bbf59929f38f2a73d65baae925490177a87dcdf5f91e701cf30221ced0905283cde1733c5adf585a0d1685cda50bc3217478847d05d6759a4ee53b9f92c70fc48721ce67771dd800756b33f064d5082e2a2d15f85abcceee79d7d4176677f2c4cd90b572b5b3cde3eab8e256c381d1f638b19ee33b94786209248e6e030c0f5460f46ba7fe1d70a4f174f695370e1b0e9aa7b06bae012044c694319b5f9eb336337ac26ab0b081f5b5b58529dd9fc59c613a2c18a162e5c4872598b9722c2e711e96d3b95eaa1f873af76579b97e24387898e557b49a44618729354bfe32d46a88f14bed294e1cd9855
```

```
a = 2
b = T * pow(a, -1, n) % n      # T = int.from_bytes(b"flag", "big")
sig_T = (sign_a * sign_b) % n
assert pow(sig_T, e, n) == T % n   # valid signature on "flag"
```

Sign a, sign b, convert to int and nultiply by mod n. thats the signature. I don't know the math, but thats how it works. fine by me.

DONE. 

endian was little, not big.

its 11:20.
10 minute break.

##### Hashing
password hashing with salt is cool!

##### SHA 1
We need to do a 3 bytes prefix hash collision. Reminds me of col challenge in pwnable lol
I guess brute force?
```
hacker@cryptography~sha-1:~$ cat /challenge/run 
#!/usr/bin/exec-suid -- /usr/bin/python3 -I

import hashlib


flag = open("/flag").read()
prefix_length = 6
flag_hash = hashlib.sha256(flag.encode("latin")).hexdigest()
print(f"{flag_hash[:prefix_length]=}")

collision = bytes.fromhex(input("Colliding input? ").strip())
collision_hash = hashlib.sha256(collision).hexdigest()
print(f"{collision_hash[:prefix_length]=}")
if collision_hash[:prefix_length] == flag_hash[:prefix_length]:
    print("Collided!")
    print(flag)
```
so 1 million attempts.
from 000000 to ffffff
not bruteforce. use hashlib.
15:57
Lets learn how to compute a collision using hashlib

##### SHA 2
```
===== Welcome to Cryptography! =====
In this series of challenges, you will be working with various cryptographic mechanisms.

In this challenge you will hash data with a Secure Hash Algorithm (SHA256).
You will compute a small proof-of-work.
Your goal is to find response data, which when appended to the challenge data and hashed, begins with 2 null-bytes.


challenge (b64): 9blsa0f1r9JXjlbwM3oiIa3WHEpvSncfGZtV/8Q54yg=
response (b64): 
```

```
import base64

import hashlib

import time

from pwn import *

  

io = process("/challenge/run")

  

io.recvuntil(b"challenge (b64): ")

b64_string = io.recvline().decode().strip()

  

challenge_bytes = base64.b64decode(b64_string)

  
  

def proof_of_work(data: bytes) -> tuple[bytes, str]:

    nonce = 0

    while True:

        byte_length = max(1, (nonce.bit_length() + 7) // 8)

        nonce_bytes = nonce.to_bytes(byte_length, byteorder="big")

  

        h = hashlib.sha256(data + nonce_bytes)

  

        if h.digest().startswith(b"\x00\x00"):

            return nonce_bytes, h.hexdigest()

  

        nonce += 1

  
  

start_time = time.time()

response_bytes, valid_hash = proof_of_work(challenge_bytes)

elapsed = time.time() - start_time

  

print(f"Valid hash:  {valid_hash}")

print(f"Time taken:  {elapsed:.4f}s")

  

b64_response = base64.b64encode(response_bytes)

io.recvuntil(b"response (b64): ")

io.sendline(b64_response)

print(io.recvall(timeout=2).decode())

io.close()
```

I used a generated script that calculate the nonce (more like nonsence).

##### Trust
Interesting. I should watch it again since I rushed before I started working.
8.12.26 19:15

Certificate:
A blob of data that includes parameters such as e, n (public key) and a signer. Then you can hash it.
Then we can sign the hash using RSA.
We can confirm the signature using RSA verify signature if we get the hash of the blob before the signature.

##### TLS 1
```
hacker@cryptography~tls-1:~$ /challenge/run 
===== Welcome to Cryptography! =====
In this series of challenges, you will be working with various cryptographic mechanisms.

In this challenge you will work with public key certificates.
You will be provided with a self-signed root certificate.
You will also be provided with the root private key, and must use that to sign a user certificate.


root key d: 0x2caa2cc8d95dd4c39a78393eba190c4fe82fd402e03781f7e1f49cd9d929590ba4abfed00c9ca3160bf5e1fb02e7906673eece76c5aeb1a119a6c5d62de6e482c18a2578d382956e2082ca7234251f5d02d43f4fed99eb019efa5d8c772b907ba5de6ef3ba75b6c45bc884c44943415d1c9c88bb90960c2d8ea6872a0c0407ba9f8844cd2fd8d37e0108a5ac2306cb7a7700fea7b25cb01f069292c08a2f380a8d97cfd60b678229cc9c63ce6baccf002cd70b36d09add8b492dbd98724af8823bfd0831439bbd077f587c23ab136fd460f2991c145718017277e64fdc85342b1c9fa127fca35a907bc1829818b5e8577f35e0e9a3f23c8a915b7a20a79caa51
root certificate (b64): eyJuYW1lIjogInJvb3QiLCAia2V5IjogeyJlIjogNjU1MzcsICJuIjogMTgzNjA1MjU2NTU4MTcwNTc2NjM0MzY4NzU2ODg3NTgwNjM4NDUzNjM4OTgyMjgxNDgyNzA4NDEwMjMwODEwMTYzMjc3MjIxNjQyNTI4NDE2NDY4NzQ5NzU2MjE3NTg0MTI0NjAzNTM1NTE4MjkzNDY0MDU3MTA3NzM5MTMwMTY0ODE5MzY4Mjg0MTA2NTAyMTA3MTU5MDIxNjUwMjA3NzM2MTY0MzM4NzI2MzA5NzQ0MTc2Mjc0MTIxNDAyNjI0OTgxMTg1NjY3MTY5NzUyMDA5MjUyNzAxNjgxNTgxMzc2ODg4MjI3OTU0MzY5NTk1NzYyOTAxMTgyMzI3MTA3MTIxMjgzNDYwMDIxNTI0Njg5MzI3MjM2MzI2ODkzOTYzNjEzOTQ5NDkwMDQwODcyMjU3NDkxNDg5MjY3ODgxNjIwMDE2OTM5MTE5OTIyMzExNTU4ODI0NjA4NzAxMTA1NDQyODQ0NTE0NzUzMTcwMjc0MDE3Mzc5NzMyMzc3NDU3NTE0MzMzODkxMTI5NzgyMTUxNjg5MzUwMTU2MTU0OTc1NjE2MTA3MzYwNzg4NTg4ODE2NTc0NzgyMjczNDAwOTAxMDkzNzc2ODk0NzMyMTQwNDg0NDIzOTI5NjgwNDExNDE3NDI0NzE2NTE2NjEyNjYwMzE2NjgwMjQ2OTUxNzQ4OTk2NTc1Njg0NTAxNjkyMDU1ODAyODUxMjEzMjA1MjgwNDU2MzcyOTk2NzY1NDU1MjgyNDUyOTA0MDQ5NTAwMDgxNDU3OTE1NDY1ODE1NDc2ODgwMDc5ODE1NTU1MjkxMjAwOTQxNDd9LCAic2lnbmVyIjogInJvb3QifQ==
root certificate signature (b64): Vpsr/3ARRKKS3etBFhEwFIOG/I7GX2zwUU4oVWwpQMspmW/f/bUBFsJuny9JJmrwpHTjDwvMi8X9gYEGlKvP1jc8Jhfz5CS4PayjfMFAmS+O7FRLq+A/nR8EtU7HcQM9tWSm98J5F/X/5SUW0rQL9Cv+kMlm+Tt8nqLIep/wvnp7xTusD/Ub/Oz+E1uLaGJQjBcxhk4IVhryxBAML5d090fvIT9ppV37MdvxRcxN57i8ErW5VEoneOTK25JztcNQ9Pa+VoAkO8yzIVqoECz7/QnsY0/RIiVgPZv7RD7P47xqdiCT0vdxFL1j6I50q6BW1NixW9941JpBSexI1TaJFQ==
user certificate (b64):
```

21:53
I hate it.
I forgot to hash it.

##### TLS 2
I want to give up on this crap of a subject. 
I am moving on and will complete this later.

