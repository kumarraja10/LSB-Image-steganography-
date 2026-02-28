

# 🖼️ Image Steganography in C (LSB Technique)

## 📌 Introduction
This project demonstrates **Image Steganography** using the **Least Significant Bit (LSB)** technique in C.  
The goal is to hide a secret file inside a BMP image such that the image looks visually unchanged to the human eye.  
Both **encoding (hiding data)** and **decoding (retrieving data)** processes are implemented.

---

## ⚙️ Features
- Hide any secret file inside a BMP image.
- Retrieve the hidden file back from the stego image.
- Works at the **bit-level** using LSB manipulation.
- Preserves the original image appearance.
- Handles BMP headers safely to avoid corruption.
- Validates image capacity before encoding.

---

## 🛠️ Implementation Details
### Encoding Process
1. **Read & Validate Inputs** – Ensure cover image, secret file, and output file are valid.
2. **Open Files Safely** – Prevent crashes due to missing files.
3. **Check Capacity** – Verify if the image can store the secret file.
4. **Copy BMP Header** – Preserve first 54 bytes of the BMP.
5. **Embed Data**:
   - Magic string (`STEGO`) for validation.
   - Secret file extension size.
   - Secret file extension (e.g., `.txt`).
   - Secret file size (in bytes).
   - Secret file data (bit-by-bit into LSBs).
6. **Copy Remaining Bytes** – Keep unused image data intact.

### Decoding Process
1. **Skip BMP Header** – Ignore first 54 bytes.
2. **Extract Magic String** – Confirm hidden data exists.
3. **Retrieve Extension Size & Extension** – Rebuild file type.
4. **Retrieve File Size** – Know how many bytes to extract.
5. **Extract Secret Data** – Collect bits from LSBs and reconstruct the file.
6. **Write Output File** – Save the recovered secret file.

---

## 📂 Project Structure


---

## 🚀 How to Run
### Compile
```bash
gcc encode.c utils.c -o encode
gcc decode.c utils.c -o decode

./encode -e cover.bmp secret.txt stego.bmp
./decode -d stego.bmp output.txt

