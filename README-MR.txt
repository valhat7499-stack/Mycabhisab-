MY CAB HISAB - पहिली Android prototype आवृत्ती

या प्रोजेक्टमध्ये सध्या:
- Ride / CNG / Expense entry
- Rapido / Uber / Private source
- Amount आणि किलोमीटर
- Dashboard income, expense, CNG आणि profit गणना
- फोनमध्ये स्थानिक डेटा सेव्ह
- History

महत्त्वाच्या मर्यादा:
- हा source project आहे; APK फाइल अजून build झालेली नाही.
- Email login आणि cloud backup पुढील टप्प्यात Firebase जोडून करायचे आहेत.
- सध्या डेटा फक्त या फोनमध्ये राहतो. App data clear/uninstall केल्यास backup नसल्याने नोंदी जाऊ शकतात.

मोबाईलवर APK build करण्यासाठी:
1. GitHub account उघडा.
2. नवीन repository तयार करा: MyCabHisab
3. या ZIP मधील सर्व फाइल्स repository मध्ये upload करा.
4. GitHub मध्ये Actions tab उघडा.
5. "Build My Cab Hisab APK" workflow Run करा.
6. Workflow पूर्ण झाल्यावर Artifacts मधून My-Cab-Hisab-APK डाउनलोड करा.
7. ZIP मधील app-debug.apk फोनवर डाउनलोड करून install करा.
   Android Settings मध्ये त्या browser/file manager ला "Install unknown apps" परवानगी द्यावी लागू शकते.

पुढील टप्पा:
Firebase Email Login + Cloud Firestore backup जोडण्यासाठी Firebase project configuration आवश्यक आहे.
