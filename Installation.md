# Run from source
To get started with Hell Snake, follow these steps:

1. Clone the repository to your local machine:

    ```
    git clone https://github.com/Noloxs/hell_snake.git
    ```

2. Navigate to the project directory:

    ```
    cd hell-snake
    ```

3. __Optional:__ run in python virtual environment using:
    
    ```
    python -m venv .venv
    ```

    and then activate it using:

    ```
    source .venv/bin/activate
    ```

4. Install the required dependencies:

    ```
    pip install -r requirements.txt
    ```

## Makefile usage (replaces other installation)

1. Initialize using
    ```
    make init
    ```
2. Run all QA using make
    ```
    make lint test
    ```
3. Run HellSnake
    ```
    make run
    ```

Look into the Makefile for the exact targets and what the do.