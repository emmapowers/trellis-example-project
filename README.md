# Trellis Example Project

A starter template for building apps with [Trellis](https://github.com/emmapowers/trellis).

## Setup

1. Install [Pixi](https://pixi.sh) if you haven't already:

   ```bash
   curl -fsSL https://pixi.sh/install.sh | bash
   ```

2. Clone this repo:

   ```bash
   git clone https://github.com/emmapowers/trellis-example-project
   cd trellis-example-project
   ```

3. Start a shell with dependencies:

   ```bash
   pixi shell
   ```

4. Run the app:

   ```bash
   pixi run start
   ```

## Project Structure

```text
src/todo_example/
├── main.py       # Starts the server
├── app.py        # Root component
├── components.py # UI components
└── state.py      # State management
```

Modify these files or replace them entirely with your own app.
