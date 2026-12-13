# धान भंडारण योजना एवं लागत कैलकुलेटर (PWA)

## डिफ़ॉल्ट लॉगिन
- **User ID:** `admin`
- **Password:** `dhan@2026`

## शामिल फाइलें (6)
- `index.html` — मुख्य वेब एप्लीकेशन
- `manifest.json` — मोबाइल PWA मैनिफेस्ट
- `sw.js` — ऑफलाइन सर्विस वर्कर
- `icon-192.png` व `icon-512.png` — ऐप आइकन
- `README.md` — उपयोग व होस्टिंग गाइड

## GitHub Pages पर ऐप लाइव करने का तरीका
1. `dhan-bhandaran-github-pwa.zip` को **Extract (अनज़िप)** करें।
2. GitHub.com पर नई **Public** Repository बनाएँ (जैसे `dhan-bhandaran-app`)।
3. **Add file → Upload files** से सभी 6 फाइलें अपलोड कर **Commit changes** दबाएँ।
4. **Settings → Pages → Build and deployment** में Branch: `main` और Folder: `/ (root)` चुनकर **Save** करें।
5. 1–2 मिनट में आपका लिंक (`https://username.github.io/dhan-bhandaran-app/`) लाइव हो जाएगा।
6. मोबाइल Chrome में लिंक खोलकर **Install App / Add to Home Screen** दबाएँ।