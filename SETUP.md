# ഷെയർഡ് ബജറ്റ് പ്ലാനർ – സെറ്റപ്പ് (10 മിനിറ്റ്, ഫ്രീ)

## 1. Firebase പ്രോജക്റ്റ്
1. https://console.firebase.google.com → **Add project** (Analytics വേണ്ട).
2. Build → **Realtime Database** → **Create database** → ലൊക്കേഷൻ: Europe/Singapore ഏതെങ്കിലും → **Locked mode** തിരഞ്ഞെടുക്കുക.
3. Realtime Database → **Rules** ടാബിൽ താഴെയുള്ളത് പേസ്റ്റ് ചെയ്ത് **Publish**:

```json
{
  "rules": {
    "rooms": {
      "$room": {
        ".read": "$room.length >= 8",
        ".write": "$room.length >= 8"
      }
    }
  }
}
```

(റൂം കോഡ് അറിയുന്നവർക്ക് മാത്രമേ ആ റൂമിലെ ഡാറ്റ കാണാൻ/മാറ്റാൻ പറ്റൂ. `rooms` മൊത്തമായി ലിസ്റ്റ് ചെയ്യാൻ പറ്റില്ല.)

4. Project settings (⚙️) → **Your apps** → **Web (</>)** → ആപ്പ് രജിസ്റ്റർ ചെയ്യുക → കിട്ടുന്ന `firebaseConfig`-ലെ `apiKey`, `authDomain`, `projectId` എടുക്കുക.
5. `databaseURL` Realtime Database പേജിന്റെ മുകളിൽ കാണാം (`https://xxxx-default-rtdb.firebaseio.com`).

## 2. index.html-ൽ പേസ്റ്റ് ചെയ്യുക
ഫയലിൽ `FIREBASE_CONFIG` കണ്ടെത്തി 4 മൂല്യങ്ങളും മാറ്റുക.

## 3. GitHub Pages-ൽ പബ്ലിഷ് ചെയ്യുക
1. റിപ്പോയിൽ `index.html` കമ്മിറ്റ് ചെയ്യുക.
2. Settings → **Pages** → Source: *Deploy from a branch* → `main` / `(root)` → Save.
3. `https://<username>.github.io/<repo>/` ലിങ്ക് രണ്ടുപേർക്കും ഫോണിൽ തുറക്കാം. (ബ്രൗസർ മെനുവിൽ **Add to Home screen** കൊടുത്താൽ ആപ്പ് പോലെ.)

## 4. ഉപയോഗം
- ആദ്യം തുറക്കുമ്പോൾ പേരും **റൂം കോഡും** ചോദിക്കും. രണ്ടുപേരും ഒരേ കോഡ് അടിക്കണം.
- ഒരാൾ ചേർക്കുന്ന/തിരുത്തുന്ന/ഡിലീറ്റ് ചെയ്യുന്ന ചെലവുകൾ ഉടൻ മറ്റേയാളുടെ ഫോണിലും മാറും.
- ഓരോ ചെലവിലും ആര് ചേർത്തു എന്ന് കാണിക്കും.

> ശ്രദ്ധിക്കുക: റൂം കോഡ് ഒരു പാസ്‌വേഡ് പോലെയാണ്. എളുപ്പം ഊഹിക്കാവുന്നത് (12345678) ഇടരുത്; "പുതിയത്" ബട്ടൺ ഉപയോഗിച്ച് റാൻഡം കോഡ് എടുക്കുന്നതാണ് നല്ലത്.

## 5. Google ലോഗിൻ (രണ്ട് ഇമെയിൽ മാത്രം ആക്സസ്)
1. Firebase → **Authentication** → Get started → **Sign-in method** → **Google** → Enable → Save.
2. Authentication → **Settings** → **Authorized domains** → Add domain: `shabeer-pk.github.io`
3. Realtime Database → **Rules** → `database.rules.json`-ലെ മുഴുവൻ കോഡ് പേസ്റ്റ് ചെയ്ത് **Publish**.
4. ആപ്പ് തുറന്ന് Google ലോഗിൻ → റൂം കോഡ് + പങ്കാളിയുടെ Gmail നൽകുക. ആ രണ്ട് ഇമെയിലിന് മാത്രമേ ഡാറ്റ കാണാനും മാറ്റാനും കഴിയൂ.
