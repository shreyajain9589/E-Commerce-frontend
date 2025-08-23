# E-Commerce Frontend

![License](https://img.shields.io/badge/license-MIT-green)

A modern, responsive e-commerce frontend built with **React**, **Vite**, and **Tailwind CSS**. Designed for fast performance and seamless deployment on GitHub Pages.

🔗 **Live Demo:**  
[https://shreyajain9589.github.io/E-Commerce-frontend/](https://shreyajain9589.github.io/E-Commerce-frontend/)

---

## 📦 Features

- ⚡ **Fast Development**: Powered by Vite for quick builds and hot module replacement.
- 🎨 **Responsive UI**: Fully styled with Tailwind CSS for a mobile-first, utility-first approach.
- 🛒 **E-commerce Components**: Includes product listings, shopping cart, and checkout UI components.
- 🚀 **Optimized for GitHub Pages**: Configured with `base: '/E-Commerce-frontend/'` for correct asset loading.

---

## 🛠️ Technologies Used

- **React**: JavaScript library for building user interfaces.
- **Vite**: Next-generation, fast build tool.
- **Tailwind CSS**: Utility-first CSS framework for rapid UI development.
- **GitHub Pages**: Static site hosting for deployment.

---

## 🧪 Development Setup

### 1. Clone the repository

```bash
git clone https://github.com/shreyajain9589/E-Commerce-frontend.git
cd E-Commerce-frontend
````

### 2. Install dependencies

```bash
npm install
```

### 3. Run the development server

```bash
npm run dev
```

* Open your browser and navigate to [http://localhost:5173](http://localhost:5173) to view the app.

---

## 🚀 Deployment to GitHub Pages

This project is automatically deployed to GitHub Pages using GitHub Actions. On every push to the `main` branch, the `dist` folder is built and deployed to the `gh-pages` branch.

To manually deploy:

1. Build the project

```bash
npm run build
```

2. Deploy to GitHub Pages

```bash
npx gh-pages -d dist
```

---

## 🧩 Folder Structure

```
E-Commerce-frontend/
├── public/            # Static assets
├── src/               # React components and pages
├── dist/              # Build output (for deployment)
├── .gitignore         # Git ignore file
├── package.json       # Project metadata and dependencies
├── tailwind.config.js # Tailwind CSS configuration
├── vite.config.js     # Vite build tool configuration
└── README.md          # Project documentation
```

---

## 🧑‍💻 Contributing

Contributions are welcome! If you have suggestions or improvements:

1. Fork the repository
2. Create a new branch (`git checkout -b feature-branch`)
3. Commit your changes (`git commit -am 'Add new feature'`)
4. Push to the branch (`git push origin feature-branch`)
5. Create a new Pull Request

---

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
