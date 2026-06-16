# -Birinchi-React-loyiha-Vite-bilan
1. Loyihani yaratish va ishga tushirish
Terminalingizni oching va quyidagi buyruqlarni ketma-ket bajaring:

Bash
# 1. Yangi Vite loyihasini yaratish
npm create vite@latest mening-react-ilovam -- --template react

# 2. Loyiha papkasiga kirish
cd mening-react-ilovam

# 3. Kerakli kutubxonalarni (dependencies) yuklash
npm install

# 4. Mahalliy serverni ishga tushirish
npm run dev
Server ishga tushgach, terminalda http://localhost:5173 kabi havola paydo bo'ladi. Brauzerda ushbu havolani oching.

2. src/App.jsx faylini o'zgartirish
Loyihangiz ichidagi src/App.jsx faylini oching, undagi barcha kodlarni o'chirib, o'rniga quyidagi kodni joylashtiring. Bu yerda so'ralgan barcha shartlar (o'zgaruvchilar, ternary operator, hisoblangan ustun va komment) bajarilgan:

JavaScript
import React from 'react';

function App() {
  // 1. Kamida 3 ta JS o'zgaruvchisi
  const foydalanuvchiIsmi = "Ali";
  const yosh = 17;
  const sevimliTil = "JavaScript";
  
  // Conditional rendering uchun qo'shimcha o'zgaruvchi
  const tizimgaKirgan = true;

  return (
    <div style={{ padding: '20px', fontFamily: 'sans-serif' }}>
      {/* 2. JSX ichida kommentariya yozish */}
      <h1>Mening Shaxsiy React Komponentim</h1>
      <hr />

      {/* O'zgaruvchilarni JSX ichida {} yordamida chiqarish */}
      <section>
        <h2>Foydalanuvchi Ma'lumotlari:</h2>
        <p><strong>Ism:</strong> {foydalanuvchiIsmi}</p>
        <p><strong>Yoshi:</strong> {yosh} da</p>
        <p><strong>Dasturlash tili:</strong> {sevimliTil}</p>
      </section>

      <hr />

      {/* 3. Ternary operator yordamida conditional rendering */}
      <section>
        <h2>Tizim holati:</h2>
        {tizimgaKirgan ? (
          <p style={{ color: 'green' }}>Xush kelibsiz, {foydalanuvchiIsmi}! Siz tizimdasiz.</p>
        ) : (
          <p style={{ color: 'red' }}>Iltimos, tizimga kiring.</p>
        )}
      </section>

      <hr />

      {/* 4. Hisoblangan ustun (matematik ifoda) */}
      <section>
        <h2>Hisob-kitob bo'limi:</h2>
        <p>Matematik amal (15 + 25) natijasi: <strong>{15 + 25}</strong></p>
        <p>Siz {yosh} yoshdasiz. 5 yildan keyin <strong>{yosh + 5}</strong> yoshga to'lasiz.</p>
      </section>
    </div>
  );
}

export default App;
