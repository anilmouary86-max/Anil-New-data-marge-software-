# Formate Fixer

Browser-based Excel merge tool. Multiple data Excel files ko ek Format Excel me merge karta hai, columns map karta hai, aur output ko clean format me deta hai. Koi install ya server nahi chahiye.

## Use kaise karein
1. `index.html` ko Chrome/Edge me kholo (ya GitHub Pages link).
2. **Format Excel** aur **Data Excel** select karo.
3. **Merge** dabao, mapping check karo, aur download karo.

## Features
- **Saved column mapping**: mapping columns ke naam se save hoti hai (file ya sheet ke naam se nahi). Ek baar map hua column dobara map nahi karna padta. Manual change kabhi bhi kar sakte ho.
- **Smart header match** (exact, smart, manual) aur duplicate ID detection.
- **Yellow columns**: format me jo column yellow hai, usme text ka pehla letter capital aur baaki small hota hai.
- **Output formatting**: sab cells par border aur column width 12.
- Original format ki styling preserve hoti hai (ExcelJS).

## Notes
- Mapping browser ke localStorage me save hoti hai, isliye same browser aur same link se use karo.
- Libraries CDN se load hoti hain (SheetJS, ExcelJS, Lucide), isliye internet chahiye.

## GitHub Pages
Repo → Settings → Pages → Branch `main` / root → Save. Link: `https://<username>.github.io/<repo-name>/`
