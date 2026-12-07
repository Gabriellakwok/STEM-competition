## 1 Making the VM
* Downloading UTM
* Making a linux machine

-what making the machine looks like

<img width="1728" height="1117" alt="Screenshot 2026-12-07 at 7 35 56 PM" src="https://github.com/user-attachments/assets/64ec51db-d2ef-49cb-9bab-b571d91a9341" />

---


-our mistake: we were supposed to eject the disk first- it just booted back into the installer

<img width="1728" height="1117" alt="Screenshot 2026-11-29 at 4 36 29 PM" src="https://github.com/user-attachments/assets/f3b3163f-81b1-46c9-ade4-a70366e8bf96" />

---

-like setting up a real computer!

<img width="1728" height="1117" alt="Screenshot 2026-11-29 at 4 14 54 PM" src="https://github.com/user-attachments/assets/c1560f7d-e9d9-4509-84d0-d7bd9c06e72a" />

---
## 2 Configuring files
* Making sure that the database works

-used completely fake data, from BBC Sherlock (2010) characters _(this is completely non-commercial, as in late 2026 and early 2027, so not a violation of copyright)_

<img width="1728" height="1117" alt="Screenshot 2026-12-07 at 7 32 44 PM" src="https://github.com/user-attachments/assets/1fdb229e-dfe0-4d64-aab9-ccbe337ede84" />

---

-adding a staff account, making sure it's there

<img width="894" height="196" alt="image" src="https://github.com/user-attachments/assets/f733bbc8-9093-4ce0-8198-704ac79349c8" />

---

-created three files

<img width="744" height="122" alt="image" src="https://github.com/user-attachments/assets/fcce379f-7630-4012-8fa7-b4bc37cd194d" />


* `-rw-r--r--` means everyone can read it
* `-rw------- 1 clinicstaff clinicstaff` owned by clinic staff/root can read
* `-rw-r--r--`, owned by root- only root can read it

---

-token (control 5.16)

![Uploading image.png…]()
