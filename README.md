# the-snake
A classic Snake game built with Python and pygame-ce. The project focuses on clean game logic, modular architecture, and reliability — every core mechanic is covered by automated tests.

## Features

- **Built with pygame-ce:** Smooth rendering and input handling with the community edition of pygame.
- **Automated Testing:** Game logic (movement, collision detection, food handling) is validated with a `pytest` test suite, including timeout guards via `pytest-timeout`.
- **Linted Code:** The codebase follows PEP 8 and is checked with `flake8`, `flake8-docstrings`, `pep8-naming`, and `pycodestyle`.
- **Modular Design:** Game logic is separated from rendering and execution flow.

## Tech Stack

- **Language:** Python
- **Graphics / Game Loop:** pygame-ce 2.5.7
- **Testing:** pytest 9.0.3, pytest-timeout 2.1.0
- **Code Quality:** flake8 7.3.0, flake8-docstrings, pep8-naming, pycodestyle

## Relevance to Current Studies

This project is a foundational exercise in deterministic logic and code reliability. The habits formed here — writing tests for every mechanic, keeping the code lint-clean, and separating logic from presentation — are directly transferable to building AI agents, where predictable behavior and rigorous testing of decision logic are critical.

In particular, the experience with `pytest` and timeout guards helps ensure that agent components do not hang or behave unpredictably, while modular design allows swapping different decision modules (e.g., rule-based vs. LLM-based) without rewriting the entire system.

## Installation & Running

1. Clone the repository:
   ```bash
   git clone https://github.com/Yaroslavsemenovv/the-snake.git
   cd the-snake

2. Create and activate a virtual environment
    ```bash
    python3 -m venv venv
    source venv/bin/activate  # For Windows: venv\Scripts\activate

3. Install dependencies:
    ```bash
    pip install -r requirements.txt

4. Run the game
    ```bash
    python main.py

5. Run the test suite:
    ```bash
    pytest    






