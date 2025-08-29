```bash
# 1. Create a new Next.js project
npx create-next-app cabro-masters --tailwind --typescript

cd cabro-masters
npm install framer-motion lucide-react
```

Now replace the contents of your **`app/page.tsx`** with this:

```tsx
import { motion } from "framer-motion";
import { Phone, MessageCircle } from "lucide-react";

export default function Home() {
  return (
    <div className="font-sans text-gray-800 scroll-smooth">
      {/* Navbar */}
      <nav className="fixed top-0 w-full bg-white shadow z-50">
        <div className="max-w-6xl mx-auto flex justify-between items-center p-4">
          <h1 className="text-xl font-bold">Cabro Masters & Civil Works</h1>
          <div className="space-x-4">
            <a href="#services">Services</a>
            <a href="#gallery">Gallery</a>
            <a href="#contact">Contact</a>
          </div>
        </div>
      </nav>

      {/* Hero Section */}
      <section
        id="hero"
        className="h-screen bg-cover bg-center flex items-center justify-center text-white text-center"
        style={{
          backgroundImage:
            "url('https://images.unsplash.com/photo-1581090120871-7f3c26cbb2d2?auto=format&fit=crop&w=1500&q=80')",
        }}
      >
        <motion.div
          initial={{ opacity: 0, y: 40 }}
          animate={{ opacity: 1, y: 0 }}
          transition={{ duration: 1 }}
        >
          <h2 className="text-4xl md:text-6xl font-bold drop-shadow-lg">
            Cabro Masters & Civil Works
          </h2>
          <p className="mt-4 text-xl md:text-2xl drop-shadow">
            Quality Paving • Civil Engineering • Landscaping
          </p>
          <a
            href="#contact"
            className="inline-block mt-6 bg-green-600 hover:bg-green-700 px-6 py-3 rounded-2xl text-lg"
          >
            Get in Touch
          </a>
        </motion.div>
      </section>

      {/* Services Section */}
      <section id="services" className="py-20 bg-gray-100">
        <div className="max-w-6xl mx-auto text-center">
          <h3 className="text-3xl font-bold mb-10">Our Services</h3>
          <div className="grid md:grid-cols-3 gap-6">
            {[
              { title: "Cabro Paving", desc: "Durable & aesthetic paving solutions." },
              { title: "Civil Works", desc: "Professional civil construction services." },
              { title: "Landscaping", desc: "Beautiful, functional outdoor spaces." },
            ].map((s, i) => (
              <div key={i} className="bg-white p-6 rounded-2xl shadow-lg">
                <h4 className="text-xl font-semibold mb-2">{s.title}</h4>
                <p>{s.desc}</p>
              </div>
            ))}
          </div>
        </div>
      </section>

      {/* Gallery Section */}
      <section id="gallery" className="py-20">
        <div className="max-w-6xl mx-auto text-center">
          <h3 className="text-3xl font-bold mb-10">Our Work</h3>
          <div className="grid md:grid-cols-3 gap-6">
            {[1, 2, 3, 4, 5, 6].map((i) => (
              <motion.img
                key={i}
                src={`https://source.unsplash.com/400x300/?paving,construction&sig=${i}`}
                alt="Cabro Work"
                className="w-full h-64 object-cover rounded-2xl shadow"
                whileHover={{ scale: 1.05 }}
              />
            ))}
          </div>
        </div>
      </section>

      {/* Contact Section */}
      <section id="contact" className="py-20 bg-gray-900 text-white text-center">
        <h3 className="text-3xl font-bold mb-6">Contact Us</h3>
        <p className="mb-6">We are ready to transform your spaces.</p>
        <div className="flex justify-center gap-6">
          <a
            href="tel:0742253914"
            className="flex items-center gap-2 bg-green-600 px-6 py-3 rounded-2xl shadow hover:bg-green-700"
          >
            <Phone /> Call
          </a>
          <a
            href="https://wa.me/254742253914"
            target="_blank"
            rel="noopener noreferrer"
            className="flex items-center gap-2 bg-green-500 px-6 py-3 rounded-2xl shadow hover:bg-green-600"
          >
            <MessageCircle /> WhatsApp
          </a>
        </div>
      </section>

      {/* Footer */}
      <footer className="bg-gray-800 text-gray-300 py-6 text-center">
        <p>© {new Date().getFullYear()} Cabro Masters & Civil Works. All rights reserved.</p>
      </footer>
    </div>
  );
}
