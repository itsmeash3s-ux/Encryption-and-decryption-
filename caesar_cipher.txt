def caesar_cipher(text, shift, mode):
    result = ""

    if mode == "decrypt":
        shift = -shift

    for char in text:
        if char.isalpha():
            # Preserve uppercase and lowercase letters
            start = ord('A') if char.isupper() else ord('a')
            new_char = chr((ord(char) - start + shift) % 26 + start)
            result += new_char
        else:
            # Keep spaces, numbers, and symbols unchanged
            result += char

    return result


# Main Program
print("=== Caesar Cipher Program ===")
message = input("Enter your message: ")
shift = int(input("Enter shift value: "))

choice = input("Choose (E)ncrypt or (D)ecrypt: ").strip().upper()

if choice == "E":
    encrypted = caesar_cipher(message, shift, "encrypt")
    print("Encrypted Message:", encrypted)

elif choice == "D":
    decrypted = caesar_cipher(message, shift, "decrypt")
    print("Decrypted Message:", decrypted)

else:
    print("Invalid choice! Please enter E or D.")