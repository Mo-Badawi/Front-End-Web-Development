# 📚 Study Night – Front-End Testing & Optimization

My final project for the **Udacity Front-End Web Development** course. The work was to take an existing flashcard web app (**Study Night**), test it and get it ready for production.

![Study Night home page](starter/images/homePage.png)

---

## ✅ What I Did

- **Project setup**: set up npm, ESLint and Prettier
- **Unit tests** with **Mocha + Chai**: checked that the `shuffle()` logic returns a real permutation
- **End-to-end tests** with **Cypress**:
  - Form tests: create a set and add a card, with happy and unhappy paths
  - Navigation tests: Home, About and Card Sets pages
- **Optimization**: minified the files and compressed the images with **Parcel**
- **Automation**: Gulp tasks to run the dev server, unit tests and Cypress

---

## 🧰 Tech Stack

`JavaScript` · `HTML` · `CSS` · `Mocha` · `Chai` · `Cypress` · `Parcel` · `Gulp` · `ESLint` · `Prettier`

---

## 📂 Structure

```
├── starter/            # Study Night app (HTML, CSS, JS, data, images)
├── test/               # Mocha unit tests
├── cypress/e2e/        # Cypress end-to-end tests
├── gulpfile.js         # Gulp tasks (parcel, test, cypress)
├── cypress.config.js
└── package.json
```

---

## ⚙️ Run It

```bash
npm install

npx gulp            # start the app with Parcel at http://localhost:1234
npm test            # Mocha unit tests
npm run cypress:run # Cypress E2E tests (the app must be running)
```

The original course brief is in [COURSE_INSTRUCTIONS.md](COURSE_INSTRUCTIONS.md).

---

## 📜 License

Course starter code © Udacity. See [LICENSE.txt](LICENSE.txt).
