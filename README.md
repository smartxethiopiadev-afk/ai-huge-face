# Gemma Chat

1. Public GitHub repo ፍጠር፤ እነዚህን ፋይሎች (.github ፎልደርን ጨምሮ) ወደ main ስቀል።
2. Settings → Secrets and variables → Actions → New repository secret: `API_KEY` (ረጅም የራስህ password)።
3. Actions → Build APK → Run workflow። ካለቀ በኋላ Releases ውስጥ `app-arm64-v8a-release.apk` አውርድ (ለአብዛኛው ስልክ)።
4. Actions → AI Run → Run workflow። ለማቆም Cancel workflow።
5. App → ⚙️ → `username/repo` እና API_KEY አስገባ።

ማሳሰቢያ
- GitHub Actions እንደ server መጠቀም ከGitHub ደንብ ጋር ሊጋጭ ይችላል። ለአጭር ሙከራ ብቻ ተጠቀም።
- አዲስ APK ስትጭን አሮጌውን መጀመሪያ አጥፋ (signing key በየ build ይቀየራል)።
- CPU ላይ ስለሚሰራ መልስ ዘገምተኛ ነው።
