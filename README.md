import React, { useEffect, useState, useRef } from "react";

// GridShop.jsx
// Single-file React component (TailwindCSS assumed) that implements:
// - Responsive product grid with image navigation (carousel)
// - Grid buttons (tags/filters) above the grid
// - Add / Edit / Delete products (modal form)
// - Drag & drop reordering via up/down controls
// - Persist to localStorage

export default function GridShop() {
  const [products, setProducts] = useState(() => {
    try {
      const raw = localStorage.getItem("gridshop.products");
      return raw ? JSON.parse(raw) : sampleProducts();
    } catch (e) {
      return sampleProducts();
    }
  });

  const [filter, setFilter] = useState("All");
  const [q, setQ] = useState("");
  const [modalOpen, setModalOpen] = useState(false);
  const [editing, setEditing] = useState(null);
  const fileRef = useRef(null);

  useEffect(() => {
    localStorage.setItem("gridshop.products", JSON.stringify(products));
  }, [products]);

  function sampleProducts() {
    return [
      {
        id: genId(),
        title: "Watermelon - Sweet",
        price: 12000,
        images: [
          "https://images.unsplash.com/photo-1567306226416-28f0efdc88ce?w=800&q=60",
          "https://images.unsplash.com/photo-1506806732259-39c2d0268443?w=800&q=60",
        ],
        tags: ["Fruit", "Seasonal"],
        description: "Fresh watermelon from local farms.",
      },
      {
        id: genId(),
        title: "Premium Perfume 50ml",
        price: 45000,
        images: [
          "https://images.unsplash.com/photo-1522335789203-aabd1fc54bc9?w=800&q=60",
        ],
        tags: ["Fragrance", "Popular"],
        description: "Long lasting oriental perfume.",
      },
      {
        id: genId(),
        title: "Nuts Mix (1kg)",
        price: 30000,
        images: [
          "https://images.unsplash.com/photo-1544025162-d76694265947?w=800&q=60",
        ],
        tags: ["Snacks"],
        description: "Mixed nuts, roasted and salted.",
      },
    ];
  }

  function genId() {
    return Math.random().toString(36).slice(2, 9);
  }

  function openAdd() {
    setEditing({ id: null, title: "", price: "", images: [], tags: [], description: "" });
    setModalOpen(true);
  }

  function openEdit(p) {
    setEditing({ ...p });
    setModalOpen(true);
  }

  function saveEdit(obj) {
    if (!obj.title) return alert("Please add a product title");
    if (!obj.id) {
      obj.id = genId();
      setProducts([obj, ...products]);
    } else {
      setProducts(products.map((x) => (x.id === obj.id ? obj : x)));
    }
    setModalOpen(false);
    setEditing(null);
  }

  function removeProduct(id) {
    if (!confirm("Delete this product?")) return;
    setProducts(products.filter((p) => p.id !== id));
  }

  function moveProduct(id, dir) {
    const i = products.findIndex((p) => p.id === id);
    if (i < 0) return;
    const copy = [...products];
    const j = dir === "up" ? i - 1 : i + 1;
    if (j < 0 || j >= copy.length) return;
    [copy[i], copy[j]] = [copy[j], copy[i]];
    setProducts(copy);
  }

  const tags = ["All", ...new Set(products.flatMap((p) => p.tags))];

  const visible = products.filter((p) => {
    const tagOK = filter === "All" || (p.tags || []).includes(filter);
    const qOK = !q || p.title.toLowerCase().includes(q.toLowerCase()) || (p.tags || []).join(" ").toLowerCase().includes(q.toLowerCase());
    return tagOK && qOK;
  });

  return (
    <div className="min-h-screen bg-slate-50 p-6">
      <header className="max-w-6xl mx-auto mb-6">
        <div className="flex items-center justify-between">
          <h1 className="text-2xl font-semibold">GridShop — editable product grid</h1>
          <div className="flex gap-2">
            <button onClick={openAdd} className="px-4 py-2 bg-indigo-600 text-white rounded shadow">Add product</button>
            <button onClick={() => { localStorage.removeItem('gridshop.products'); setProducts(sampleProducts()); }} className="px-4 py-2 border rounded">Reset sample</button>
          </div>
        </div>

        <div className="mt-4 flex flex-wrap gap-2">
          {tags.map((t) => (
            <button key={t} onClick={() => setFilter(t)} className={`px-3 py-1 rounded-full border ${filter===t? 'bg-indigo-600 text-white' : 'bg-white'}`}>
              {t}
            </button>
          ))}

          <input value={q} onChange={(e)=>setQ(e.target.value)} placeholder="Search title or tag..." className="ml-auto px-3 py-1 border rounded" />
        </div>
      </header>

      <main className="max-w-6xl mx-auto">
        {visible.length === 0 ? (
          <div className="text-center py-12">No products match.</div>
        ) : (
          <div className="grid grid-cols-1 sm:grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-6">
            {visible.map((p) => (
              <ProductCard key={p.id} product={p} onEdit={() => openEdit(p)} onDelete={() => removeProduct(p.id)} onMoveUp={() => moveProduct(p.id, 'up')} onMoveDown={() => moveProduct(p.id, 'down')} />
            ))}
          </div>
        )}
      </main>

      {modalOpen && editing && (
        <Modal onClose={() => { setModalOpen(false); setEditing(null); }}>
          <ProductForm initial={editing} onCancel={() => { setModalOpen(false); setEditing(null); }} onSave={saveEdit} />
        </Modal>
      )}

      <footer className="max-w-6xl mx-auto mt-8 text-center text-sm text-slate-500">GridShop • Editable demo • Images from Unsplash</footer>
    </div>
  );
}

function ProductCard({ product, onEdit, onDelete, onMoveUp, onMoveDown }) {
  const [idx, setIdx] = useState(0);
  const images = product.images && product.images.length ? product.images : ["https://via.placeholder.com/800x600?text=No+Image"];

  useEffect(()=>{
    const t = setInterval(()=> setIdx((i)=> (i+1)%images.length), 4000);
    return ()=> clearInterval(t);
  }, [images.length]);

  return (
    <div className="bg-white rounded-lg shadow p-3 flex flex-col">
      <div className="relative overflow-hidden rounded-md">
        <img src={images[idx]} alt={product.title} className="w-full h-44 object-cover" />
        {images.length>1 && (
          <div className="absolute left-2 top-2 flex gap-1">
            <button onClick={()=> setIdx((i)=> (i-1+images.length)%images.length)} className="px-2 py-1 bg-white/70 rounded">◀</button>
            <button onClick={()=> setIdx((i)=> (i+1)%images.length)} className="px-2 py-1 bg-white/70 rounded">▶</button>
          </div>
        )}
      </div>

      <div className="mt-3 flex-1">
        <h3 className="font-semibold">{product.title}</h3>
        <p className="text-sm text-slate-500 mt-1">{product.description}</p>
      </div>

      <div className="mt-3 flex items-center justify-between">
        <div>
          <div className="text-lg font-bold">{formatPrice(product.price)}</div>
          <div className="text-xs text-slate-500">{(product.tags||[]).join(' • ')}</div>
        </div>

        <div className="flex flex-col gap-2">
          <div className="flex gap-1">
            <button onClick={onEdit} className="px-2 py-1 border rounded">Edit</button>
            <button onClick={onDelete} className="px-2 py-1 border rounded">Delete</button>
          </div>
          <div className="flex gap-1">
            <button onClick={onMoveUp} className="px-2 py-1 border rounded">↑</button>
            <button onClick={onMoveDown} className="px-2 py-1 border rounded">↓</button>
          </div>
        </div>
      </div>
    </div>
  );
}

function formatPrice(p) {
  if (!p) return "-";
  return new Intl.NumberFormat('en-US').format(p) + " IQD";
}

function Modal({ children, onClose }) {
  return (
    <div className="fixed inset-0 bg-black/40 flex items-center justify-center z-50">
      <div className="bg-white rounded-lg shadow-lg w-full max-w-2xl p-4 relative">
        <button onClick={onClose} className="absolute right-3 top-3 text-slate-600">✕</button>
        {children}
      </div>
    </div>
  );
}

function ProductForm({ initial, onSave, onCancel }) {
  const [form, setForm] = useState({ ...initial });
  const fileRef = useRef(null);

  function onFile(e) {
    const f = e.target.files && e.target.files[0];
    if (!f) return;
    const reader = new FileReader();
    reader.onload = (ev) => {
      setForm((s) => ({ ...s, images: [...(s.images||[]), ev.target.result] }));
    };
    reader.readAsDataURL(f);
  }

  function removeImage(i) {
    setForm((s) => ({ ...s, images: s.images.filter((_, idx) => idx !== i) }));
  }

  return (
    <div>
      <h2 className="text-xl font-semibold mb-3">{form.id ? 'Edit product' : 'Add product'}</h2>
      <div className="grid grid-cols-1 gap-3">
        <input value={form.title} onChange={(e)=> setForm({...form, title: e.target.value})} placeholder="Title" className="px-3 py-2 border rounded" />
        <input value={form.price} onChange={(e)=> setForm({...form, price: Number(e.target.value)})} placeholder="Price (numbers)" className="px-3 py-2 border rounded" />
        <input value={(form.tags||[]).join(',')} onChange={(e)=> setForm({...form, tags: e.target.value.split(',').map(s=>s.trim()).filter(Boolean)})} placeholder="Tags (comma separated)" className="px-3 py-2 border rounded" />
        <textarea value={form.description} onChange={(e)=> setForm({...form, description: e.target.value})} placeholder="Description" className="px-3 py-2 border rounded" />

        <div>
          <label className="block text-sm">Images</label>
          <div className="flex gap-2 items-center mt-2 flex-wrap">
            {(form.images||[]).map((im, i) => (
              <div key={i} className="relative">
                <img src={im} alt="preview" className="w-24 h-16 object-cover rounded" />
                <button onClick={()=> removeImage(i)} className="absolute -top-1 -right-1 bg-white rounded-full border px-1">×</button>
              </div>
            ))}

            <label className="px-3 py-2 border rounded cursor-pointer">
              + Upload
              <input type="file" accept="image/*" onChange={onFile} className="hidden" ref={fileRef} />
            </label>
          </div>
        </div>

        <div className="flex gap-2 justify-end">
          <button onClick={onCancel} className="px-4 py-2 border rounded">Cancel</button>
          <button onClick={()=> onSave(form)} className="px-4 py-2 bg-indigo-600 text-white rounded">Save</button>
        </div>
      </div>
    </div>
  );
}

