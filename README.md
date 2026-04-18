const express = require("express");
const cors = require("cors");

const app = express();
app.use(cors());
app.use(express.json());

let products = [
  { id: 1, name: "حليب", price: 100 },
  { id: 2, name: "خبز", price: 50 },
  { id: 3, name: "سكر", price: 200 }
];

app.get("/products", (req, res) => {
  res.json(products);
});

app.post("/products", (req, res) => {
  const product = { id: products.length + 1, ...req.body };
  products.push(product);
  res.json(product);
});

app.listen(5000, () => {
  console.log("🚀 Almarsa API running on port 5000");
});{
  "name": "almarsa-frontend",
  "private": true,
  "scripts": {
    "dev": "next dev"
  },
  "dependencies": {
    "next": "14.0.0",
    "react": "18.2.0",
    "react-dom": "18.2.0"
  }
}http://localhost:5000/productsimport { useEffect, useState } from "react";

export default function Home() {
  const [products, setProducts] = useState([]);

  useEffect(() => {
    fetch("http://localhost:5000/products")
      .then(res => res.json())
      .then(data => setProducts(data));
  }, []);

  return (
    <div style={{ padding: 20 }}>
      <h1>🛒 المرصه</h1>
      <p>منصة السوق المحلي</p>

      {products.map(p => (
        <div key={p.id} style={{
          border: "1px solid #ccc",
          margin: 10,
          padding: 10,
          borderRadius: 8
        }}>
          <h2>{p.name}</h2>
          <p>{p.price} MRU</p>
          <button>شراء</button>
        </div>
      ))}
    </div>
  );
}# المرصه 🛒

منصة لبيع المنتجات والخدمات

## التشغيل

### Backend
cd server
npm install
npm start

### Frontend
cd frontend
npm install
npm run devgit init
git add .
git commit -m "Almarsa initial version"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/almarsa.git
git push -u origin mainhttps://github.com/YOUR_USERNAME/almarsa.git
