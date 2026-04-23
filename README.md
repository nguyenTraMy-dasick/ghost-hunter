# 👻 Ghost Hunter — OS Process Visualizer

> *"Not all processes are alive."*

A lightweight, interactive visualization that simulates operating system processes — including the infamous **zombie processes** — in a dynamic, real-time environment.

🔗 **Live Demo**
👉 https://nguyentramy-dasick.github.io/ghost-hunter/

---

## 🧠 Concept

In operating systems, a **zombie process** is a process that has completed execution but still has an entry in the process table.

This project turns that abstract concept into something you can **see, interact with, and understand intuitively**.

Instead of reading definitions, you *watch the system evolve*.

---

## ⚙️ Features

* 🔵 **Running processes** — active, consuming CPU
* 🟢 **Sleeping processes** — idle but alive
* 🔴 **Zombie processes** — dead, yet still haunting the system 👻
* 📊 Real-time stats dashboard (CPU, memory, process count)
* 🧩 Interactive process list (select, inspect)
* 🖱️ Click-to-select visualization
* ➕ Spawn new processes
* ☠️ Kill processes (with realistic zombie behavior)

---

## 🎮 Interaction

| Action            | Effect                       |
| ----------------- | ---------------------------- |
| Click node        | View process info            |
| `+ spawn process` | Create a new process         |
| `+ spawn zombie`  | Create a zombie process      |
| `kill selected`   | Kill a process (if possible) |

> ⚠️ Zombie processes cannot be killed directly — just like in real OS behavior.

---

## 🧪 Why This Exists

Learning operating systems can feel abstract and unintuitive.

This project aims to:

* Bridge theory and intuition
* Visualize invisible system behavior
* Make OS concepts **visceral instead of theoretical**

---

## 🛠️ Tech Stack

* **HTML5 Canvas** — rendering engine
* **Vanilla JavaScript** — logic & simulation
* **CSS** — minimal UI styling

No frameworks. No dependencies. Just raw logic.

---

## 🧩 Architecture Overview

* Each process is modeled as an object:

  * PID, state, CPU, memory
  * position, velocity (for animation)
* A render loop (`requestAnimationFrame`) drives:

  * physics updates
  * visual state transitions
* Zombies maintain a **parent reference**

  * visualized via dashed connection lines

---

## ⚠️ Realism vs Simulation

This is a **conceptual visualization**, not a real OS monitor.

But it preserves key truths:

* Zombies have **no CPU usage**
* They persist until **parent handles them**
* They still occupy system resources

---

## 🚀 Getting Started

Clone the repo and open `index.html`:

```bash
git clone https://github.com/nguyenTraMy-dasick/ghost-hunter.git
cd ghost-hunter
open index.html
```

Or just use the live demo.

---

## 📌 Future Ideas

* Process tree visualization
* Signal handling (`SIGKILL`, `SIGCHLD`)
* Scheduler simulation
* Multi-core CPU behavior
* Dark-mode hacker UI 😏

---

## ✨ Author

Built with curiosity (and a bit of obsession) by
**Trà My Nguyen**

---

## 🧠 Final Thought

> "A zombie process is not dangerous because it runs…
> but because it *refuses to disappear*."
