# e-Passport for Intestinal Care

- [繁體中文版](README_zh.md)
- An **Android (Java)** based project named **e-Passport for Intestinal Care**. This continues from the previous semester’s project **FIDO Mobile Authentication** (binding with mobile phone IMEI for identity verification).
The goal is to enable medical visits **without carrying the National Health Insurance card**. Last semester completed the mobile binding function, and this semester’s objective is to develop the **e-Passport mobile app**.

![Project Demo](demo_image/UI_ePassport.png)


## System Requirements
- **Development Tool**: Android Studio 4.1.1 or above (latest version recommended)
- **JDK**: 1.8 (Java 8 compatible)
- **Android SDK**:
  - Compile SDK Version: 29
  - Target SDK Version: 29
  - Min SDK Version: 19
- **Device Requirements**:
  - Android smartphone/tablet, Android 4.4 (KitKat, API 19) or above



## Project Structure
```bash
EMPassport/                  
├─ app/src/main/java/com/fju/empassport
│  ├─ BloodActivity.java        # Page for blood-related functions
│  ├─ ChemistryActivity.java    # Page for chemical test functions
│  ├─ ContactActivity.java      # Contact page
│  ├─ DiseaseActivity.java      # Disease information/management page
│  ├─ EduActivity.java          # Health education page
│  ├─ EffectActivity.java       # Page for recording treatment/medication effects
│  ├─ ImageActivity.java        # Image display or upload page
│  ├─ LoginActivity.java        # User login page
│  ├─ MainActivity.java         # Main page (app entry point)
│  ├─ MealActivity.java         # Meal record page
│  ├─ ProfileActivity.java      # User profile management page
│  ├─ RadiationActivity.java    # Radiation treatment/test record page
│  ├─ RecordActivity.java       # Health record page
│  └─ SearchActivity.java       # Search functionality page
└─ ...   
```