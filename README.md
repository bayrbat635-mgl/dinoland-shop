# Dinoland Toy Store – GitHub Pages дээр байршуулах заавар

## Файлууд
| Файл | Юу хийдэг |
|---|---|
| `index.html` | Дэлгүүрийн нүүр хуудас (сагс, захиалга) |
| `products.json` | Барааны жагсаалт (нэр, үнэ, ангилал, зураг) |
| `admin.html` | Бараа, үнэ засах удирдлагын самбар |
| `images/` | Барааны зургууд (админаас оруулахад энд хадгалагдана) |
| `logo.png`, `favicon.png` | Лого |

## 1. Нэг удаа хийх: сайтаа GitHub дээр гаргах
1. https://github.com дээр бүртгүүлнэ.
2. Баруун дээд «+» → **New repository**. Нэр: `dinoland`, **Public** сонгоод үүсгэнэ.
3. **uploading an existing file** дээр дарж энэ хавтас доторх бүх файл, `images` хавтсыг чирж оруулаад **Commit changes** дарна.
4. **Settings → Pages**: Source = **Deploy from a branch**, Branch = `main`, folder = `/ (root)` → **Save**.
5. 1–2 минутын дараа сайт `https://ТАНЫ-НЭР.github.io/dinoland/` хаяг дээр гарна.

## 2. Нэг удаа хийх: засварын токен авах
1. GitHub → профайл зураг → **Settings → Developer settings → Personal access tokens → Fine-grained tokens → Generate new token**.
2. Repository access: **Only select repositories** → `dinoland`.
3. Permissions → Repository permissions → **Contents: Read and write**.
4. Үүсгээд гарсан токеныг хуулж аваад аюулгүй газар хадгална. Түүнийг хэнд ч бүү өг.

## 3. Бараа, үнэ засах
1. `https://ТАНЫ-НЭР.github.io/dinoland/admin.html` нээнэ (эсвэл сайтын доод талын «Админ»).
2. GitHub нэр, репозиторийн нэр (`dinoland`), branch (`main`), токенээ оруулаад **Холбогдох**.
3. Нэр, үнэ, хуучин үнэ (хямдрал), ангилал, онцлох, зургийг засна. «Бараа нэмэх», 🗑 ашиглана.
4. **Хадгалах ба сайтад нийтлэх** дарна. 1–2 минутын дараа сайт шинэчлэгдэнэ.

Токенгүй хүн админ хуудсыг нээсэн ч юуг ч өөрчилж чадахгүй.

## 4. Утас, Facebook өөрчлөх
`index.html` файлыг GitHub дээр нээж (харандаа дүрс), `CONFIG` гэсэн мөрийг засна:
`PHONES` (утаснууд), `FB_ID` (Messenger-д), `EMAIL` (имэйлээр захиалга авах бол), `FB_URL`.

## Анхаарах зүйл
- Захиалга автоматаар хадгалагдахгүй. Хэрэглэгч «Захиалга баталгаажуулах» дарсны дараа Messenger, SMS, имэйлээр илгээнэ.
- Токенийг зөвхөн өөрийн төхөөрөмж дээр «сануулах» сонго. Бусдын компьютер дээр бүү хадгал.
- Өөрийн домэйн (жишээ нь dinoland.mn) авбал Settings → Pages → Custom domain хэсэгт холбоно.
