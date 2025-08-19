Got it 👍 — here’s a **complete `README.md` file** you can directly use in your project:
# 🌐 Modern Website agni.ai

A sleek, interactive, and modern website built with **React**, **Tailwind CSS**, and smooth **animations**.  
It features an engaging design with **motion effects** and a fully functional contact form powered by **[Web3Forms](https://web3forms.com/)** – a free contact form to email service API.  

---

## ✨ Features

- 🎨 **Modern UI/UX** with Tailwind CSS  
- ⚡ **React + Vite** setup for blazing fast performance  
- 🎬 Smooth **animations & motion effects** for interactivity  
- 📩 **Contact Form** using Web3Forms API – no backend required  
- 📱 **Responsive Design** optimized for all screen sizes  
- 🛠️ Easy to customize and extend  

---

## 🛠️ Tech Stack

- **React.js** – Frontend Framework  
- **Tailwind CSS** – Styling  
- **Framer Motion** – Animations & Transitions  
- **Web3Forms API** – Contact Form to Email Service  
- **Vite** – Fast bundler & dev server  

---

## 📂 Project Structure


modern-website/
│── public/              # Static assets
│── src/
│   ├── components/      # Reusable components (Navbar, Hero, Contact, etc.)
│   ├── pages/           # Main pages
│   ├── App.jsx          # Root component
│   ├── index.css        # Global styles
│   └── main.jsx         # Entry point
│── .env                 # API keys (for Web3Forms if needed)
│── package.json         # Dependencies & scripts
│── README.md            # Project documentation


---

## ⚙️ Installation & Setup

1. **Clone the repo**


git clone https://github.com/your-username/agni-ai.git
cd modern-website


2. **Install dependencies**


npm install

3. **Run development server**

npm run dev


4. **Build for production**

npm run build


## 📩 Contact Form (Web3Forms Setup)

1. Go to [Web3Forms](https://web3forms.com/).
2. Get your **Access Key**.
3. Add it in your form as a hidden field:


<input type="hidden" name="access_key" value="YOUR_ACCESS_KEY" />


4. That’s it 🎉 – form submissions will go directly to your email.


## 🎬 Animations Example

Using **Framer Motion** for smooth animations:

import { motion } from "react/motion";

<motion.div 
  initial={{ opacity: 0, y: 50 }}
  animate={{ opacity: 1, y: 0 }}
  transition={{ duration: 0.8 }}
>
  Hello, Modern Web!
</motion.div>


---

## 🚀 Deployment

Easily deploy on:

* [Vercel](https://vercel.com/)
* [Netlify](https://www.netlify.com/)
* [Render](https://render.com/)

Run:

npm run build


and deploy the `/dist` folder.

---



