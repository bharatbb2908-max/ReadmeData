---
title: Validation & Picklist Values
deprecated: false
hidden: false
metadata:
  robots: index
---
# Picklist Schemas & Strict Field Validation

To preserve system alignment, specific fields inside the `masterdata` JSON block are bound to strict database picklists. The values provided must exactly align with our allowed system strings, including precise case management and character spacing. Mismatched values will trigger an immediate error response.

## 1. Client Gender (`ClientGender`)

- **Male**
- **Female**
- **Unknown**

## 2. Client Marital Status (`ClientMaritalStatus`)

- **Single**
- **Married**
- **Separated**
- **Divorced**
- **Widow**
- **Widower**
- **Widowed**
- **Life Partner**
- **Common Law**
- **Unknown**

## 3. Relationship to Client (`RelationshipToClient`)

- **Self**
- **Spouse**
- **Parent**
- **Child**
- **Brother**
- **Sister**
- **Grandparent**
- **Grandchild**
- **Aunt**
- **Uncle**
- **Uncle/Aunt**
- **Niece/Nephew**
- **Cousin**
- **In-Law**
- **Friend**
- **Caretaker**
- **Guardian**
- **Domestic Partner**
- **Estate Rep**
- **Proposed Estate Rep**
- **Estate Tax Accountant**
- **Estate Tax Attorney**
- **Attorney**
- **Power of Attorney**
- **Ex-Spouse**
- **Father**
- **Fiance**
- **Potential Client**
- **Other**

## 4. Geographic States (`ClientState` & `ContactState`)

Must use standard, fully capitalized state names rather than two-letter abbreviations:

- `Alabama`, `Alaska`, `Arizona`, `Arkansas`, `California`, `Colorado`, `Connecticut`, `Delaware`, `District of Columbia`, `Florida`, `Georgia`, `Hawaii`, `Idaho`, `Illinois`, `Indiana`, `Iowa`, `Kansas`, `Kentucky`, `Louisiana`, `Maine`, `Maryland`, `Massachusetts`, `Michigan`, `Minnesota`, `Mississippi`, `Missouri`, `Montana`, `Nebraska`, `Nevada`, `New Hampshire`, `New Jersey`, `New Mexico`, `New York`, `North Carolina`, `North Dakota`, `Ohio`, `Oklahoma`, `Oregon`, `Pennsylvania`, `Rhode Island`, `South Carolina`, `South Dakota`, `Tennessee`, `Texas`, `Utah`, `Vermont`, `Virginia`, `Washington`, `West Virginia`, `Wisconsin`, `Wyoming`, `Not Applicable`

## 5. System Active Litigation Names (`Litigation`)

The value passed into the `Litigation` field maps the entire intake engine to a target case type. It must exactly match one of these configured sandboxed strings:

- **General Litigations:** `General Inquiry`, `Personal Injury`, `Products Liability`, `Premises Liability`, `Assault`, `Asbestos`, `Mesothelioma`, `Lung Cancer`, `Medical Malpractice`, `Motor Vehicle Accident`, `Workers Compensation`, `Labor Law/Construction`, `Aviation`, `Other Litigations`, `Other`
- **Environmental & Toxic Tort:** `9/11`, `BioLabs Chlorine Fire`, `Chlorpyrifos`, `Dicamba Personal Injury`, `Moss Landing Vistra Fire`, `xAI Southaven Plant`
- **Mass Tort & Pharma Device:** `Abbott FreeStyle Libre Glucose Monitor`, `Bausch & Lomb EnVista`, `Cartiva Toe Implant`, `Cooper Surgical IVF Solution`, `Depo-Provera`, `Dupixent`, `Hair Texture Products`, `Hernia Mesh`, `Hip Devices`, `Ocaliva Other`, `Semaglutide - NAION`, `Talcum Powder`
- **Commercial & Consumer Protection:** `Abercrombie & Fitch`, `Cannabis Consumer Class Action`, `Cannabis Personal Injury`, `Crypto.com Sports Gambling`, `DigiPower Bitcoin Mining`, `Grand Design Frame Failure Class Action`, `Joe & The Juice`, `Kalshi Sports Gambling Class Action`, `Lululemon Class Action`, `Overdraft Charges`, `Polymarket Sports Gambling`, `Primo Water`, `Stake Gambling Class Action`
- **Digital Harm & Institutional Liability:** `AI Chatbot Self-Harm`, `CSA`, `Gender-Motivated Violence Act`, `Geneva-Waterloo School Districts Abuse and Harassment`, `NYC Legionnaires`, `NYC Text Scandal`, `Roblox CSA`, `Roblox Child Gambling`, `Snapchat Drug Overdoses`, `Social Media Harm`

<br />
