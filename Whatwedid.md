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
* Used an AI to walk us through these setting configurations

-Making sure that the database works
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
-token in memory (5.17)

<img width="1123" height="464" alt="Screenshot 2026-12-07 at 8 01 48 PM" src="https://github.com/user-attachments/assets/e20ff181-9162-4014-98ce-3cda09c99084" />

---

-was building the container image when we occurred another mistake: the VM's clock was wrong:

<img width="1118" height="366" alt="Screenshot 2026-12-07 at 8 07 28 PM" src="https://github.com/user-attachments/assets/8d218976-6eea-4718-8c9d-18a2ffa4e664" />

---

-fixed the clock, worked until third step where the base Ubuntu image already ships with a user at number 1000 (called ubuntu)

<img width="1091" height="559" alt="Screenshot 2026-12-07 at 8 48 15 PM" src="https://github.com/user-attachments/assets/330df38e-5502-4c95-a038-2db24dd9b067" />

-edited

<img width="1099" height="648" alt="image" src="https://github.com/user-attachments/assets/a31279f7-62e9-4836-b0ec-bfe5b1f2cf49" />

-worked!

<img width="1728" height="1117" alt="image" src="https://github.com/user-attachments/assets/e3fb2149-be67-4d65-b6b8-183a0dadb8c7" />

* now I have set up the dummy clinic. next step is a manual test to make sure that the controls are configured correctly


## 3 Manual test of configurations
