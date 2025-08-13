# 🎮 Angular Checkers Game

A classic **Checkers** game implemented in **Angular 19** using a **service-driven architecture** for clean, maintainable logic separation.  
The game includes **piece movement**, **capture mechanics**, **king promotion**, **turn switching**, and a **reset option** — all inside a **responsive board UI** with a smooth gradient background.

---

## 🌐 Live Demo

👉 [Click here to try the app](https://ahmad-889.github.io/checkers/)

---

## 🎯 What I Built

This project is designed with **standalone components** and a **centralized game service** to handle all gameplay logic.  
Here’s the breakdown:

* ✅ `CheckersComponent`: Renders the game board, pieces, and handles click interactions  
* ✅ `GameService`: Manages the board state, move validation, capturing, turn switching, and win detection  
* ✅ Fully responsive layout that scales to fit any screen without scrolling  
* ✅ Animated gradient background for a visually appealing experience

---

## 💡 Key Features

* 🏁 **8×8 checkers board** with alternating light/dark cells  
* 🎯 **Turn-based play** — Red always starts first  
* ⚔ **Piece capturing** with jump moves  
* 👑 **King promotion** when a piece reaches the opposite end  
* 🔄 **Reset button** to restart the game instantly  
* 📱 Fully responsive — no need to scroll, fits entirely on screen  
* 🌈 **Animated gradient background** for an attractive design

---

## 🧱 Technologies Used

* Angular 19 (Standalone Components)
* TypeScript
* SCSS (Responsive design + animated background)
* Service-based state management

---

## 📸 Screenshot

![Checkers Game](public/Screenshot.png)

---

## 📁 Project Structure


```
src/
└── app/
├── components/
│ └── checkers/
│ ├── checkers.component.ts # Board rendering & user interaction
│ ├── checkers.component.html # Game board layout
│ └── checkers.component.scss # Styling & responsive adjustments
├── services/
│ └── game.service.ts # Game logic: moves, captures, kinging, turn handling
└── app.component.ts # Root component
```

## 🚀 Running the Project

Install Angular CLI if you haven't:

```bash
npm install -g @angular/cli
```

Install dependencies and serve:

```bash
npm install
ng serve
```

Visit `http://localhost:4200` to see the custom directives in action.

---

## 🔗 Author
Made with ❤️ by
Muhammad Ahmad
