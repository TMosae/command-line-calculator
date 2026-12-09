# Command-Line Calculator

A lightweight, interactive command-line calculator built in Python. It runs directly in the terminal and handles basic arithmetic operations with built-in input validation and zero-division protection.

## Features

- **Core Arithmetic:** Supports addition (`+`), subtraction (`-`), multiplication (`*`), and division (`/`).
- **Continuous Loop:** Perform multiple calculations in a single session until you choose to exit.
- **Error Handling:** Safely catches non-numeric inputs and prevents division-by-zero crashes.
- **Zero Dependencies:** Runs using only Python's standard library.

## Project Structure

```text
command-line-calculator/
├── main.py        # Main application logic and CLI menu loop
└── README.md      # Project documentation
```

## Getting Started

### Prerequisites

- Python 3.8 or higher installed on your system.

### Installation

1. **Clone the repository:**
   ```bash
   git clone https://github.com/TMosae/command-line-calculator.git
   ```

2. **Navigate to the project directory:**
   ```bash
   cd command-line-calculator
   ```

## Usage

Run the script from your terminal:

```bash
python3 main.py
```

Follow the on-screen menu prompts to choose an operation (`1`–`5`) and enter your numbers.

### Example Session

```text
=== Command-Line Calculator ===

Select operation:
1. Add (+)
2. Subtract (-)
3. Multiply (*)
4. Divide (/)
5. Exit
Enter choice (1/2/3/4/5): 1
Enter first number: 15
Enter second number: 7.5
Result: 15.0 + 7.5 = 22.5

Select operation:
1. Add (+)
2. Subtract (-)
3. Multiply (*)
4. Divide (/)
5. Exit
Enter choice (1/2/3/4/5): 4
Enter first number: 10
Enter second number: 0
Result: 10.0 / 0.0 = Error: Cannot divide by zero.

Select operation:
1. Add (+)
2. Subtract (-)
3. Multiply (*)
4. Divide (/)
5. Exit
Enter choice (1/2/3/4/5): 5
Goodbye!
```

## Future Improvements

- [ ] Add exponentiation (`**`) and modulus (`%`) operations
- [ ] Add a session history log to view previous calculations
- [ ] Support single-line expression parsing (e.g., `12 + 8`)

## Contributing

Contributions, issues, and feature requests are welcome:

1. Fork the repository.
2. Create a new feature branch (`git checkout -b feature/your-feature`).
3. Commit your changes (`git commit -m "Add your feature"`).
4. Push to the branch (`git push origin feature/your-feature`).
5. Open a Pull Request.
