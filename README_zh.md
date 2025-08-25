# 腸壽電子護照

- [English Version](README.md)
- 以 **Android(Java)** 為架構的 **腸壽電子護照**。接續上學期專題 **FIDO 行動身份驗證**（綁定手機 IMEI 碼，以進行身份驗證），目的為**未攜帶健保卡亦能夠看診**。上學期已完成手機綁定，下學期的目標為製作**電子護照 App**。

![Project Demo](demo_image/UI_ePassport.png)


## 系統需求
- **開發工具**: Android Studio 4.1.1 以上 (建議使用最新版本)
- **JDK**: 1.8 (Java 8 相容)
- **Android SDK**:
  - Compile SDK Version: 29
  - Target SDK Version: 29
  - Min SDK Version: 19
- **裝置需求**:
  - Android 手機/平板，Android 4.4 (KitKat, API 19) 以上



## 專案結構
```bash
EMPassport/                  
├─ app/src/main/java/com/fju/empassport
│  ├─ BloodActivity.java        # 血液相關功能頁面
│  ├─ ChemistryActivity.java    # 化學檢查相關功能
│  ├─ ContactActivity.java      # 聯絡人頁面
│  ├─ DiseaseActivity.java      # 疾病資訊/管理頁面
│  ├─ EduActivity.java          # 健康教育頁面
│  ├─ EffectActivity.java       # 藥物或治療效果紀錄頁面
│  ├─ ImageActivity.java        # 圖片顯示或上傳功能
│  ├─ LoginActivity.java        # 使用者登入頁面
│  ├─ MainActivity.java         # 主頁面
│  ├─ MealActivity.java         # 飲食紀錄頁面
│  ├─ ProfileActivity.java      # 個人資料管理頁面
│  ├─ RadiationActivity.java    # 放射線治療或檢查紀錄頁面
│  ├─ RecordActivity.java       # 健康紀錄頁面
│  └─ SearchActivity.java       # 搜尋功能頁面
└─ ...   
```