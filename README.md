# FOP — ncurses & Procedural Dungeon Prototypes

Early **C** and **ncurses** prototypes developed during the **Fundamentals of Programming (FOP)** course, covering interactive terminal menus, email/password validation, flat-file authentication, and a 4-floor procedural dungeon generator.

![Language](https://img.shields.io/badge/Language-C-00599C?logo=c&logoColor=white)
![UI](https://img.shields.io/badge/Terminal%20UI-ncurses-4EAA25)

---

## Overview

`FOP` collects modular experiments that formed the foundation for the final terminal roguelike ([`ROGUE`](https://github.com/sadranosaurusrex/ROGUE)):

- Building arrow-key menus in `ncurses`
- Validating user registration inputs (email format and password strength)
- Saving and authenticating accounts against `user_data.txt`
- Generating and navigating a **4-floor (`40×80`) procedural dungeon** with rooms and L-shaped corridors

## Key Components

- **`main.c` + `map_plot.c` / `map_plot.h` + `menu.c` / `menu.h`:** Main prototype combining the login menu (`menu()`) with `map_generator()` and `renderGame()`. Generates 4 floors with 6 rooms per floor (`ROOMS 6`, width/height `4–11`) distributed across a 3×2 region grid and linked sequentially by L-shaped corridors (`'.'` floors inside `'#'` walls).
- **`botton.c`:** Standalone `ncurses` arrow-key menu (`Log in`, `Create account`, `Guest mode`, `Exit`) using `A_REVERSE` highlighting.
- **`info_validation.c`:** Standalone `ncurses` input-validation test checking email structure (`@` and `.`) and password rules (≥8 chars and an uppercase letter).
- **`file.c`:** Standalone registration prototype strengthening password checks (≥8 chars, uppercase, lowercase, digit) and appending records to `user_data.txt`.
- **`login.c`:** Standalone authentication prototype verifying username/password pairs from `user_data.txt`.
- **`newgame.c`, `profile_creation.c`:** Additional companion C prototype files in the repository.

## Project Structure

```text
FOP/
├── main.c               # Entry point tying menu(), map_generator(), and floor viewer
├── map_plot.c / .h      # 4-floor (40×80) procedural room & corridor generator
├── menu.c / .h          # Menu module imported by main.c
├── botton.c             # Standalone ncurses arrow-key menu demo
├── info_validation.c    # Standalone email & password validation demo
├── file.c               # Standalone registration & user_data.txt writer
├── login.c              # Standalone login authenticator reading user_data.txt
├── newgame.c            # Additional prototype source
├── profile_creation.c   # Additional prototype source
├── user_data.txt        # Sample flat-file credential store
├── game                 # Precompiled binary
└── .gitignore
```

## Build & Run

### Prerequisites

On Ubuntu/Debian/WSL:

```bash
sudo apt-get install build-essential libncurses-dev
```

### Main 4-Floor Map Prototype

```bash
gcc main.c map_plot.c menu.c -lncurses -lm -o fop_demo
./fop_demo
```

**Map Viewer Controls:**
- `w` — Previous floor (up)
- `s` — Next floor (down)
- `q` — Quit

### Standalone Demos

```bash
gcc botton.c -lncurses -o botton && ./botton
gcc info_validation.c -lncurses -o info_validation && ./info_validation
gcc file.c -lncurses -o file_demo && ./file_demo
gcc login.c -lncurses -o login_demo && ./login_demo
```

## Notes

- In `main.c`, `newPlayerCreation()` omits a `return newplayer;` statement, so compilers with warnings enabled will flag it.
- Plaintext credentials in `user_data.txt` are strictly for coursework demonstration purposes.

## License

No license file is included in this repository.

---

<p align="center">Maintained by <a href="https://github.com/sadranosaurusrex">@sadranosaurusrex</a></p>
