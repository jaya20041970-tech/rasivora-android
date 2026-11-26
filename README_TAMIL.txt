RASIVORA Android APK - எளிய வழிமுறை

இந்த project https://rasivora.ai.studio/ இணையதளத்தை Android WebView செயலியாக திறக்கும்.

முக்கியம்:
- இணையதளத்தின் உள்ளடக்கம் செயலியில் காட்டப்படும்; அதனால் இணைய இணைப்பு தேவை.
- இந்த APK GitHub Actions மூலம் build செய்யப்படும்.
- Release APK-க்கு debug signing பயன்படுத்தப்பட்டுள்ளது. இது சோதனை/நேரடி நிறுவலுக்கானது; Google Play வெளியீட்டிற்கு தனிப்பட்ட release keystore அவசியம்.
- இணையதளத்தின் உள்ளே உள்ள அம்சங்கள் Android WebView-ல் சரியாக இயங்குகிறதா என்பதை APK நிறுவி சோதிக்க வேண்டும்.

GitHub-ல் பதிவேற்ற:
1. புதிய repository உருவாக்கவும் (உதா: rasivora-android-web).
2. ZIP-ஐ Extract செய்து உள்ளே உள்ள எல்லா கோப்புகளையும் repository-யின் root-ல் upload செய்யவும்.
3. GitHub repository-ல் Actions tab திறக்கவும்.
4. "Build RASIVORA Android APK" workflow-ஐத் தேர்ந்தெடுத்து Run workflow அழுத்தவும்.
5. Build வெற்றியடைந்ததும் கீழே Artifacts பகுதியில் RASIVORA-Android-APK பதிவிறக்கவும்.
6. ZIP-ஐ extract செய்து app-release.apk-ஐ Android phone-ல் நிறுவவும்.

பிழை வந்தால் Actions-ல் சிவப்பு பிழை உள்ள Build log-ஐ மட்டும் பகிரவும்.
