# Vue Component 🚀

ini dibuat menggunakan **Vue 3** dan menampilkan konsep penting **Component, Props, Emit, dan Reusable Component**.  
Project ini bisa dijadikan contoh skill Vue kamu di GitHub atau CV.

---

## 📌 Fitur

### 1. Dashboard

- Navbar dinamis
- Layout bersih dan rapi

### 2. Todo List

- Component `TodoItem` reusable
- Props (Parent → Child)
- Emit (Child → Parent)
- Bisa hapus todo secara interaktif

### 3. Product List

- Component `ProductCard` reusable
- Props untuk title, price, dan image
- Bisa ditampilkan di berbagai halaman
- Responsive grid layout

---

## 🚀 Cara Menjalankan Project

1. Clone repository:

```bash
git clone https://github.com/zakijuniansyah/vue-component.git
```

2. Masuk ke folder project:

```bash
cd vue-component
```

3. Install dependencies:

```bash
npm install
```

4. Jalankan project:

```bash
npm run dev
```

5. Buka di browser:

```
http://localhost:5173
```

---

## Struktur Project
```
src/
├── components/
│ ├── Navbar.vue
│ ├── TodoItem.vue
│ └── ProductCard.vue
├── views/
│ └── Dashboard.vue
└── App.vue
```
