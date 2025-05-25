Welcome to the Gulati_General_Store wiki!
import React, { useState } from "react";
import { Card, CardContent } from "@/components/ui/card";
import { Button } from "@/components/ui/button";
import { Input } from "@/components/ui/input";
import { ShoppingCart, Home, List, Filter } from "lucide-react";

const products = [
  { id: 1, name: "Rice (1kg)", price: 50, category: "Grocery" },
  { id: 2, name: "Wheat Flour (5kg)", price: 200, category: "Grocery" },
  { id: 3, name: "Coca Cola (1L)", price: 45, category: "Beverages" },
  { id: 4, name: "Chips", price: 20, category: "Snacks" },
  { id: 5, name: "Toothpaste", price: 60, category: "Household" },
  { id: 6, name: "Soap", price: 35, category: "Household" },
  { id: 7, name: "Vasmool Kesh Kala Marp 50", price: 35, category: "Household" }
];

const categories = ["All", "Grocery", "Beverages", "Snacks", "Household"];

export default function GulatiStoreApp() {
  const [cart, setCart] = useState([]);
  const [filter, setFilter] = useState("All");
  const [quantities, setQuantities] = useState({});

  const addToCart = (product) => {
    const quantity = quantities[product.id] || 1;
    const itemWithQuantity = { ...product, quantity };
    setCart((prevCart) => {
      const existingIndex = prevCart.findIndex((item) => item.id === product.id);
      if (existingIndex !== -1) {
        const updatedCart = [...prevCart];
        updatedCart[existingIndex].quantity += quantity;
        return updatedCart;
      } else {
        return [...prevCart, itemWithQuantity];
      }
    });
    setQuantities({ ...quantities, [product.id]: 1 }); // Reset quantity
  };

  const handleQuantityChange = (id, value) => {
    const quantity = Math.max(1, parseInt(value) || 1);
    setQuantities({ ...quantities, [id]: quantity });
  };

  const filteredProducts = filter === "All" ? products : products.filter(p => p.category === filter);

  const subtotal = cart.reduce((sum, item) => sum + item.price * item.quantity, 0);
  const tax = subtotal * 0.18;
  const total = subtotal + tax;

  return (
    <div className="min-h-screen p-4 bg-gray-100">
      <header className="flex justify-between items-center p-4 bg-white rounded-xl shadow mb-6">
        <div className="text-xl font-bold flex items-center gap-2">
          <Home className="text-green-600" /> Gulati General Store
        </div>
        <div className="flex items-center gap-4">
          <Filter />
          <select
            className="p-2 rounded border"
            onChange={(e) => setFilter(e.target.value)}
            value={filter}
          >
            {categories.map((cat) => (
              <option key={cat}>{cat}</option>
            ))}
          </select>
          <ShoppingCart />
          <span className="font-semibold">{cart.reduce((sum, item) => sum + item.quantity, 0)} items</span>
        </div>
      </header>

      <main className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-4">
        {filteredProducts.map((product) => (
          <Card key={product.id} className="rounded-2xl shadow">
            <CardContent className="p-4">
              <h2 className="text-lg font-bold">{product.name}</h2>
              <p className="text-gray-600">₹{product.price}</p>
              <div className="flex items-center gap-2 mt-2">
                <Input
                  type="number"
                  min="1"
                  value={quantities[product.id] || 1}
                  onChange={(e) => handleQuantityChange(product.id, e.target.value)}
                  className="w-16"
                />
                <Button className="flex-1" onClick={() => addToCart(product)}>
                  Add to Cart
                </Button>
              </div>
            </CardContent>
          </Card>
        ))}
      </main>

      <footer className="mt-6 p-4 bg-white rounded-xl shadow">
        <div className="text-sm text-gray-600">
          Subtotal: ₹{subtotal.toFixed(2)} <br />
          Tax (18%): ₹{tax.toFixed(2)} <br />
          <strong>Total: ₹{total.toFixed(2)}</strong>
        </div>
      </footer>
    </div>
  );
}
