# Case Report: The Command Line Murders (SadServers)

**Prime Suspect / Murderer:** Joe Germuska  
**Verification Status:** Solved (`md5sum` hash matched `9bba101c7369f49ca890ea96aa242dd5`)

![Final Verification Screenshot](solution.png)

---

## How We Solved the Case

### 1. Gathering the Initial Clues
Starting from the crime scene report, we pulled out the three verified leads left by the sergeant:
* **Suspect Profile:** A tall male, at least **6'0"** tall (spotted on blurry ATM security footage).
* **Evidence Left Behind:** A wallet containing membership cards for four organizations: **Rotary Club**, **Delta SkyMiles**, **Terminal City Library**, and the **Museum of Bash History**.
* **Potential Witness:** A woman named **Annabel** with blond spiky hair and a New Zealand accent, last seen leaving the nearby coffee shop right before the shots were fired.

### 2. Tracking Down the Witness
Searching the city resident records for anyone named Annabel narrowed it down to two female residents:
* **Annabel Sun** (living on Hart Place)
* **Annabel Church** (living on Buckingham Place)

Looking up both women's street records pointed us to their police interview transcripts:
* **Annabel Sun** was ruled out—she had brown hair and wasn't from New Zealand.
* **Annabel Church** was the real witness from the café. She didn't see the shooter clearly, but she saw the getaway car: a **blue Honda** with a license plate starting with **L337** and ending with **9**.

### 3. Narrowing Down the Suspects
Filtering the vehicle registry for blue Hondas with plates matching `L337...9` owned by someone at least 6'0" tall left three suspects:
* **Joe Germuska** — 6'2", plate `L337DV9`
* **Jeremy Bowers** — 6'1", plate `L3375A9`
* **Jacqui Maher** — 6'2", plate `L337WR9`

### 4. Matching the Club Memberships
Finally, we cross-referenced all three suspects against the four membership lists recovered from the wallet:
* **Delta SkyMiles:** All three were members.
* **Terminal City Library:** All three were members.
* **Museum of Bash History:** All three were members.
* **Rotary Club:** **Only Joe Germuska** was a member.

### 5. Case Closed
Because **Joe Germuska** was the only suspect matching the height requirement, the getaway car description, *and* all four club memberships, he was identified as the murderer. Submitting his name verified the case with the exact target MD5 hash.
