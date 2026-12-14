# Image-Analysis-using-different-tools

## 1. Objective

To examine digital image evidence using forensic techniques to:

- Extract and analyze EXIF metadata, including device information, timestamps, and GPS coordinates.
- Calculate cryptographic hashes to verify file integrity.
- Examine images for potential hidden or embedded data using steganography tools.

## 2. Theory & Key Concepts

### 2.1 EXIF Metadata Analysis

Exchangeable Image File Format (EXIF) metadata contains information embedded in image files. Depending on the source and file processing history, it may include:

- Camera or device manufacturer and model.
- Image creation date and time.
- Camera settings such as ISO, aperture, and exposure time.
- GPS coordinates, if location tagging was enabled.

**Forensic relevance:** EXIF metadata can provide investigative leads regarding the origin, properties, and possible geographical context of an image.

### 2.2 Cryptographic Hashing

Cryptographic hashing generates a fixed-length hash value representing the contents of a file.

- **MD5:** Produces a 128-bit hash.
- **SHA-256:** Produces a 256-bit hash and is generally preferred for forensic integrity verification.

**Forensic relevance:** Comparing hash values before and after acquisition or analysis helps determine whether the file contents have changed.

### 2.3 Steganography Analysis

Steganography is the technique of concealing information within an ordinary carrier file, such as an image, audio, or video file.

In image steganography, data may be embedded using techniques such as Least Significant Bit (LSB) manipulation.

**Forensic relevance:** Examining images for hidden payloads may help identify concealed information that is not visible during normal image viewing.

## 3. Requirements & Tools Used

**Target Evidence**
- Sample image file (e.g., `sample_photo.jpg`).

**Tools**
- Windows PowerShell – SHA-256 hash calculation.
- CertUtil – Alternative file hashing utility.
- Online EXIF Metadata Viewer – Metadata inspection.
- JavaInUse Online Steganography Tool – Steganographic data embedding and extraction demonstration.

**Environment:** Windows operating system.

## 4. Practical Implementation

### Step 1: Setting Up the Working Environment

Created a dedicated directory for image forensic analysis and placed the target image inside it.

```cmd
mkdir C:\Forensics_Output\Image_Analysis
```

<img width="994" height="144" alt="Screenshot (929)" src="https://github.com/user-attachments/assets/549a12ff-131a-42a1-8f50-a11173c29fe2" />

Copied `IndiaGate.png` into the created directory.

**Purpose:** Maintaining a separate working directory helps organize evidence files and analysis outputs.

### Step 2: Extracting EXIF Metadata

Opened an online EXIF metadata viewer and uploaded the target image for inspection.

<img width="803" height="461" alt="Screenshot (937)" src="https://github.com/user-attachments/assets/ee3b81b5-d57a-49a8-998b-e8f8fccdc7b5" />
<img width="800" height="553" alt="Screenshot (938)" src="https://github.com/user-attachments/assets/6ce1c866-2ce7-4587-99d9-4a08fddb7dcc" />
<img width="800" height="549" alt="Screenshot (939)" src="https://github.com/user-attachments/assets/dd6fcdb8-1658-4a15-a0e4-5a08a917ebed" />
<img width="800" height="545" alt="Screenshot (940)" src="https://github.com/user-attachments/assets/ac6928a9-5deb-4b68-b292-710940a9cb95" />
<img width="790" height="506" alt="Screenshot (941)" src="https://github.com/user-attachments/assets/c8be186d-ea7d-4c88-b5e9-e668cb5b5dbf" />
<img width="792" height="507" alt="Screenshot (942)" src="https://github.com/user-attachments/assets/343ac05f-be0f-4917-9b02-dc77563b6ec2" />

Examined the available metadata fields, including:

- Device manufacturer and model.
- Date and time information.
- Camera settings.
- GPS coordinates, if available.

**Purpose:** EXIF analysis helps identify embedded image properties and may provide useful investigative information.

**Observation:** Metadata availability depends on the image format, source device, and whether metadata was preserved during file transfer or editing.

### Step 3: Verifying File Integrity Using SHA-256

Used Windows PowerShell to calculate the SHA-256 hash of the target image.

```powershell
Get-FileHash -Path "C:\Forensics_Output\Image_Analysis\sample_photo.jpg" -Algorithm SHA256
```

<img width="781" height="291" alt="Screenshot (943)" src="https://github.com/user-attachments/assets/3ac8916a-e534-48c0-9fce-72143b23dbd6" />

Alternatively, used CertUtil:

```cmd
certutil -hashfile "C:\Forensics_Output\Image_Analysis\sample_photo.jpg" SHA256
```

Recorded the generated hash value for documentation and future comparison.

**Purpose:** Hash verification helps establish whether the image file remains unchanged between verification points.

### Step 4: Steganography Analysis

Used the JavaInUse Online Steganography Tool to demonstrate data embedding and extraction.

Procedure:

1. Opened the JavaInUse Online Steganography Tool in a web browser.
2. Uploaded the sample image as the carrier file.

<img width="1010" height="403" alt="Screenshot (944)" src="https://github.com/user-attachments/assets/710ab723-a417-43cd-ac29-86d782ebdd2b" />

3. Entered a test message into the data embedding field.

<img width="1010" height="406" alt="Screenshot (945)" src="https://github.com/user-attachments/assets/11a04ccd-1a47-487a-bdbc-9d6015678c48" />

4. Generated the resulting image containing the test payload.

<img width="1002" height="338" alt="Screenshot (946)" src="https://github.com/user-attachments/assets/b03c2e24-cf63-4bf4-9197-e7d086019efe" />

5. Used the extraction functionality to retrieve the embedded message.

<img width="1166" height="555" alt="Screenshot (947)" src="https://github.com/user-attachments/assets/b916c3fa-0105-4fa3-b057-f3e5079c2808" />
<img width="1161" height="437" alt="Screenshot (948)" src="https://github.com/user-attachments/assets/94d588ae-7dd2-4e02-b04d-4a9f06073ba2" />
<img width="1195" height="462" alt="Screenshot (949)" src="https://github.com/user-attachments/assets/dd9edb59-cf0c-4fb2-8510-c35c0b417573" />

6. Compared the extracted output with the original test message.

**Purpose:** This practical demonstrates how information can be concealed within image files using steganographic techniques.

**Forensic significance:** Hidden payloads may not be apparent through ordinary image viewing. Specialized tools and further examination may be required to identify embedded information.

*Note: Demonstrating successful embedding and extraction does not establish that an arbitrary image contains hidden data. Actual detection requires appropriate forensic examination.*

## 5. Observations & Results

The following activities were performed during the practical:

| Analysis | Observation |
|---|---|
| EXIF Metadata | Examined available image metadata fields. |
| SHA-256 Hashing | Generated the cryptographic hash of the target image. |
| Steganography | Demonstrated data embedding and extraction using a test payload. |

**Evidence to document:**
- Screenshot of extracted EXIF metadata.
- Screenshot showing the SHA-256 hash output.
- Screenshot of the steganography embedding process.
- Screenshot of the extracted test message.

## 6. Conclusion

The practical demonstrated three important aspects of digital image forensics: EXIF metadata examination, cryptographic hash verification, and steganography analysis.

Metadata inspection provided information about the image's embedded properties, SHA-256 hashing established a reference value for integrity verification, and the steganography exercise demonstrated how information can be concealed and subsequently extracted from an image.

These techniques contribute to the examination and documentation of digital image evidence during forensic investigations.
