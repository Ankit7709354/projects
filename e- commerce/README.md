# Shopping Portal Project

આ પ્રોજેક્ટ એક Frontend Ecommerce Store છે, જે HTML, CSS અને JavaScriptનો ઉપયોગ કરીને બનેલું છે. આમાં Storefront, Categories, Product Cards, Wishlist, Cart, Admin Dashboard, User Management, Order Management, Product Management અને Local Storage-based data persistence શામેલ છે.

## પ્રોજેક્ટનું ઉદ્દેશ્ય

આ પ્રોજેક્ટ એક ડેમો ઇકોમર્સ વેબસાઇટ તરીકે બનાવવામાં આવ્યો છે, જેથી તમે storefront, cart, wishlist, admin controls અને product catalogનું behavior local environment માં revue કરી શકો.

## ફીચર્સ

- Product catalog અને category filtering
- Wishlist અને Cart functionality
- Customer account / login flow
- Admin dashboard
- Category, subcategory અને product management
- Order management
- Local data saving via localStorage
- Responsive UI

## ફાઇલ સ્ટ્રક્ચર

- `INDEX.html` : મુખ્ય પ્રોજેક્ટ ફાઇલ
- `images/` : પ્રોડક્ટની ઈમેજ ફાઇલો
- `package.json` : જો કોઈ tooling / dependency હોય તો
- `node_modules/` : local dependency folder

## રન કરવા માટે નોધો

આ પ્રોજેક્ટ એક Backendવાળો project નથી. તે browser માં open કરીને run થાય છે. ખાસ કરીને local server through Python જરૂરી છે.

### Windows PowerShell માં command

```powershell
cd "C:\WORK\1"
py -m http.server 8000
```

જો `py` command કામ ન કરે તો:

```powershell
cd "C:\WORK\1"
python -m http.server 8000
```

## બ્રાઉઝર માં ખોલવા માટે

```text
http://localhost:8000/
```

 અથવા

```text
http://localhost:8000/INDEX.html
```

## આ project અન્યને આપતા સમય ભૂલ ન થવી જોઈએ

- Project folder અને `images` folder સાથે જ આપો
- LocalStorage data browser-level છે, એટલે project આગળ submit કરનારને જમકુ શા માટે local browser data herd થાય છે
- આ project production-ready commerce system નથી, આ એક frontend demo project છે
- Real payment, real database, real login system, real backend absent છે

## નોટિસ

- પ્રોડક્ટ images local folderમાં છે, કોઈ પણ change થતો હોય તો folder વચ્ચે image names અને product name mappings inspect કરવું
- Projectની data browser local storageમાં સંગ્રહ થાય છે, એટલે browser refresh કરવાથી data maintain રહી શકે છે
- Dummy admin credentials અને sample data projectમાં included છે

## Suggested handoff note

"આ એક Frontend ecommerce demo project છે, જે HTML/CSS/JavaScript થી બનાવવામાં આવ્યું છે. Project browser માં run થાય છે અને localStorage માટે data maintain કરે છે. Backend, database અને payment integration absent છે. Production use માટે backend/API integration જરૂરી છે."

## Dependencies / Extra packages જો add કરવી पड़े

આ project Frontend-only છે, એટલે 기본 dependency જરૂરી નથી. જો તમને આગળ styling, validation, tooling અથવા package-based setup add કરો તો તમે નીચેની commands use કરી શકો:

### npm install કરવું હોય તો

```powershell
cd "C:\WORK\1"
npm install
```

### જો extra dependency install કરવી હોય તો

```powershell
cd "C:\WORK\1"
npm install <package-name>
```

### જો project એકવાર local server સાથે run કરવું હોય તો

```powershell
cd "C:\WORK\1"
py -m http.server 8000
```

### જો dependency install 후 project run કરવો હોય તો

```powershell
cd "C:\WORK\1"
npm install
npx serve .
```

> Notes: આ project હાલ default setup માં dependency-less છે, એટલે જો extra package add ન થાય તો direct browser + Python server use થઇ શકે છે.

## Quick Run Summary

```powershell
cd "C:\WORK\1"
py -m http.server 8000
```

બ્રાઉઝર ખોલીને:

```text
http://localhost:8000/
```

## Conclusion

આ project ને કોઈ પણ developer અથવા clientને આપતા પહેલાં, તેને Frontend demo project તરીકે explain કરવું بهتر રહેશે. Project local files, browser-based rendering, localStorage dependency અને lack of backend આ特 noted રાખવું જરૂરી છે.
