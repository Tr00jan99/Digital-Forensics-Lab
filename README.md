# 🛡️ Digital Forensics: Metadata & File Analysis Lab

Welcome to my digital forensics repository. This project demonstrates the practical application of forensic tools to uncover hidden data, identify file manipulation, and analyze corrupted headers.

---

## 🧰 Forensic Tool-Kit
Below is a summary of the primary tools used in this investigation:

| Tool | Icon | Primary Command | Simple Explanation |
| :--- | :---: | :--- | :--- |
| **Exiftool** | 📸 | `exiftool <file>` | Reads hidden metadata like dates, GPS, and comments. |
| **Binwalk** | 📦 | `binwalk -e <file>` | Scans for and extracts files hidden inside other files. |
| **Strings** | 📑 | `strings <file>` | Searches for readable text sequences in binary data. |
| **File** | 🆔 | `file <file>` | Identifies the true file type regardless of its extension. |
| **Hexeditor** | 🔢 | `hexeditor <file>` | Inspects raw bytes to check for corrupted headers or secrets. |

---

## 🔍 Investigation Findings

### 🌊 1. Metadata Analysis: `ocean.jpg`
I used **Exiftool** to inspect the internal details of the image.
* **Observation**: Upon checking the comment section, a hidden flag was discovered.
* **Flag Found**: `THIS IS THE HIDDEN FLAG` ✅

> ![ocean](https://github.com/user-attachments/assets/cb1fdcc6-1ee6-4f04-ae54-36ecbbfdbfd6)
---
# snake tools 
> <img width="940" height="158" alt="image" src="https://github.com/user-attachments/assets/15bcc1cf-d04c-466c-8b8f-b6af98d2b45e" />
> <img width="621" height="496" alt="image" src="https://github.com/user-attachments/assets/70d65ba5-5449-438c-b386-09cf9759a8b0" />
> <img width="940" height="619" alt="image" src="https://github.com/user-attachments/assets/c8f1df93-226a-41e6-ab7a-7caadb4c1236" />
><img width="721" height="706" alt="image" src="https://github.com/user-attachments/assets/7d62921c-2225-48cb-9398-c3817a466d3f" />

# kali linux ocean.jpg

* Exitftool ocean.jpg to display the image details , look at the comment section , we found the flag at the comment section 
><img width="940" height="773" alt="image" src="https://github.com/user-attachments/assets/0585b303-0d6e-4ffb-b42f-2e402ece46e2" />





---

### 🐕 2. Hidden Data Extraction: `dog.jpg`
I used **Binwalk** to see if any files were nested inside the image.
* **Discovery**: Binwalk detected a Zip archive containing a file named `hidden_text.txt`.
* **Action**: I extracted the file and used the `cat` command to read its content.
* **Flag Found**: `THIS IS A HIDDEN FLAG` 🚩

> ![dog](https://github.com/user-attachments/assets/c3e06def-56a6-4c5b-9a50-fb31663e9f35)
# snake tools

> <img width="721" height="706" alt="image" src="https://github.com/user-attachments/assets/c6afc7ce-c969-4366-82b8-14c0e3a40e57" />
> <img width="665" height="534" alt="image" src="https://github.com/user-attachments/assets/6f7fc065-79eb-4837-89b3-7a339aac5cfb" />
> <img width="653" height="526" alt="image" src="https://github.com/user-attachments/assets/c88a28c8-0f2f-4d9b-b442-d33d5383d2b6" />
> <img width="648" height="515" alt="image" src="https://github.com/user-attachments/assets/1edd11c4-a815-4d14-8260-55a95b35aa31" />

# kali linux binwalk
* Binwalk dog.jpg to see if there have  a hidden file in here ,,
strings dog.jpg to display the string image ,, maybe it could be flag in the string 

> <img width="940" height="149" alt="image" src="https://github.com/user-attachments/assets/872aefbf-b1c6-40b3-93a4-585085a27e57" />
> <img width="940" height="371" alt="image" src="https://github.com/user-attachments/assets/b59885ae-078b-441a-8023-780297843184" />







---

### 🎭 3. Extension Spoofing: `solitaire.exe`
This file was masquerading as an executable (`.exe`), but the underlying data suggested otherwise.
* **Analysis**: The actual magic bytes (`89 50 4E 47 0D 0A 1A 0A`) prove it is actually a **PNG Image**.
* **Result**: The file extension must be changed from `.exe` to `.png` to view it properly. 🖼️

> <img width="193" height="183" alt="image" src="https://github.com/user-attachments/assets/c42ac867-7bd5-4241-9551-8bfb6f8deaf0" />
# Snake Tools
* This file is masquerading as a .exe, but the underlying bytes prove it is actually a PNG Image. You must fix the extension to execute/view it properly.
><img width="940" height="280" alt="image" src="https://github.com/user-attachments/assets/4984f62a-81a8-47b2-9802-17dd89f62eca" />

---

### ⚠️ 4. Corrupted Header Analysis: `.DS_Store`
I used a hex inspection tool to analyze why this file was unreadable.
* **Issue**: The first 8 bytes (`00 00 00 01 42 75 64 31`) do not match any known standard file format.
* **Verdict**: The header was likely wiped or corrupted by an attacker. ❌

><img width="127" height="155" alt="image" src="https://github.com/user-attachments/assets/8bde766b-ae5e-4993-b267-ab3023ceb3a7" />

# Snake Tools
 * Im using hex doctor , to see what happen in DS_Store file , and get the result the byte was corrupted , 

The fundamental DNA of the file (First 8 bytes) evaluates to 00 00 00 01 42 75 64 31 which does not match any known standard. It is likely the header was purposely wiped by an attacker or corrupted.

> <img width="940" height="232" alt="image" src="https://github.com/user-attachments/assets/d03ff797-9eda-4b45-816f-8e6a79255926" />




---

## 🎓 Conclusion
In digital forensics, **"never trust the file extension."** Using tools like `binwalk` and `hexeditor` is critical for discovering the truth hidden behind digital data.

---
**Prepared by:** Muhammad Syafiq bin Ridzuan  
**Course:** Cybersecurity Student @ UniKL MIIT 👨‍💻  
**Status:** Degree Level Networking & Cybersecurity Student
