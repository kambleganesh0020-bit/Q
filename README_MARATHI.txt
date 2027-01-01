=== KILLE RAHASYA — PLAY STORE APP तयार करण्याची सोपी पद्धत ===

या फोल्डरमध्ये सर्व तयार फाईल्स दिल्या आहेत:
1. www/index.html                -> तुमचा पूर्ण Kille Rahasya गेम
2. package.json                  -> Capacitor सेटअप फाईल
3. capacitor.config.json         -> अ‍ॅपचे नाव व पॅकेज ID (com.example.killerahasya हे बदला!)
4. privacy_policy.html           -> GitHub Pages वर अपलोड करायची Privacy Policy
5. play_store_listing_mr_en.txt  -> Play Store वर कॉपी-पेस्ट करायचे वर्णन

=== पुढच्या पायऱ्या (तुमच्या कॉम्प्युटरवर) ===
1. Node.js आणि Android Studio इन्स्टॉल करा.
2. या फोल्डरमध्ये Terminal / Command Prompt उघडा.
3. capacitor.config.json मध्ये "com.example.killerahasya" ऐवजी तुमचे स्वतःचे unique ID टाका (उदा. com.tumchenaav.killerahasya).
4. खालील कमांड्स एकामागोमाग एक चालवा:
   npm install
   npx cap add android
   npx cap open android
5. Android Studio उघडल्यावर:
   Build -> Generate Signed Bundle / APK -> Android App Bundle (.aab) निवडा.
   नवीन Keystore तयार करून .aab फाईल सेव्ह करा.
6. Google Play Console मध्ये लॉग इन करून ($25 नोंदणी), ही .aab फाईल, आयकॉन (512x512), स्क्रीनशॉट्स आणि privacy_policy.html ची लिंक अपलोड करा!
