# Task-02-Image-Encryption
Cybersecurity Internship Tasks
from PIL import Image

def encrypt_image(image_path, key):
    img = Image.open(image_path)
    pixels = img.load()

    width, height = img.size

    for x in range(width):
        for y in range(height):
            r, g, b = pixels[x, y]

            # Simple pixel manipulation using key
            r = (r + key) % 256
            g = (g + key) % 256
            b = (b + key) % 256

            pixels[x, y] = (r, g, b)

    img.save("encrypted_image.png")
    print("Image encrypted successfully!")

def decrypt_image(image_path, key):
    img = Image.open(image_path)
    pixels = img.load()

    width, height = img.size

    for x in range(width):
        for y in range(height):
            r, g, b = pixels[x, y]

            r = (r - key) % 256
            g = (g - key) % 256
            b = (b - key) % 256

            pixels[x, y] = (r, g, b)

    img.save("decrypted_image.png")
    print("Image decrypted successfully!")

choice = input("Enter E to Encrypt or D to Decrypt: ").upper()
key = int(input("Enter secret key (number): "))

if choice == 'E':
    encrypt_image("original_image.png", key)
elif choice == 'D':
    decrypt_image("encrypted_image.png", key)
else:
    print("Invalid choice")
