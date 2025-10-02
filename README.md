# CodeCraft_TrackCode_01
It's an encryption and decryption of text or sentences.


#!/usr/bin/env python3
ALPHABET = 'ABCDEFGHIJKLMNOPQRSTUVWXYZ !@#$%^&*'

def caesar_cipher(message: str, key: int, mode: str) -> str:
    """Return the Caesar-shifted message (only for characters in ALPHABET)."""
    result = []
    n = len(ALPHABET)
    for ch in message:
        if ch in ALPHABET:
            idx = ALPHABET.index(ch)
            if mode == 'encrypt':
                idx = (idx + key) % n
            else:  # decrypt
                idx = (idx - key) % n
            result.append(ALPHABET[idx])
        else:
            # keep characters not in ALPHABET unchanged
            result.append(ch)
    return ''.join(result)

def choose_mode() -> str:
    while True:
        resp = input("Do you want to (e)ncrypt, (d)ecrypt or (q)uit? ").strip().lower()
        if resp.startswith('e'):
            return 'encrypt'
        if resp.startswith('d'):
            return 'decrypt'
        if resp.startswith('q'):
            return 'quit'
        print("Please enter 'e' (encrypt), 'd' (decrypt) or 'q' (quit).")

def choose_key() -> int:
    max_key = len(ALPHABET) - 1
    while True:
        resp = input(f'Enter a key (0 to {max_key}): ').strip()
        if resp.isdigit():
            key = int(resp)
            if 0 <= key <= max_key:
                return key
            print(f'Key must be between 0 and {max_key}.')
        else:
            print('Please enter a non-negative integer for the key.')

def main():
    print("Simple Caesar-style cipher. Characters outside the alphabet are left unchanged.")
    while True:
        mode = choose_mode()
        if mode == 'quit':
            print('Goodbye!')
            break

        key = choose_key()

        message = input('Enter the message: ')
        # convert to uppercase to work with our ALPHABET
        message = message.upper()

        result = caesar_cipher(message, key, mode)
        print('Result:', result)
        print()  # blank line for readability

if __name__ == '__main__':
    main()
