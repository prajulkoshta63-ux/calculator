# calculator
import datetime
import logging
import os

# ==========================================
# 1. LOGGING & CUSTOM EXCEPTIONS CONFIGURATION
# ==========================================

# Configure logging to save errors to a file with timestamps
logging.basicConfig(
    filename="calculator_errors.log",
    level=logging.ERROR,
    format="%(asctime)s - %(levelname)s - %(message)s",
    datefmt="%Y-%m-%d %H:%M:%S"
)

class CalculatorError(Exception):
    """Base exception class for Secure Calculator Pro."""
    pass

class InvalidOperatorError(CalculatorError):
    """Raised when an invalid mathematical operator is provided."""
    pass

class DivisionByZeroError(CalculatorError):
    """Raised when a division by zero is attempted."""
    pass


# ==========================================
# 2. CORE CALCULATOR CLASS (OOP & Logic)
# ==========================================

class SecureCalculator:
    """Handles the core mathematical operations and file tracking."""
    
    HISTORY_FILE = "history.txt"

    def __init__(self):
        # Ensure the history file exists
        if not os.path.exists(self.HISTORY_FILE):
            with open(self.HISTORY_FILE, "w") as f:
                f.write("--- Calculation History Log ---\n")

    def add(self, a: float, b: float) -> float:
        return a + b

    def subtract(self, a: float, b: float) -> float:
        return a - b

    def multiply(self, a: float, b: float) -> float:
        return a * b

    def divide(self, a: float, b: float) -> float:
        if b == 0:
            raise DivisionByZeroError("Cannot divide a number by zero.")
        return a / b

    def calculate(self, num1: float, operator: str, num2: float) -> float:
        """Executes calculation based on operator and applies try-except-else-finally."""
        result = None
        try:
            if operator == '+':
                result = self.add(num1, num2)
            elif operator == '-':
                result = self.subtract(num1, num2)
            elif operator == '*':
                result = self.multiply(num1, num2)
            elif operator == '/':
                result = self.divide(num1, num2)
            else:
                raise InvalidOperatorError(f"Unsupported operator: '{operator}'")
        
        except (DivisionByZeroError, InvalidOperatorError) as custom_err:
            # Log custom application errors
            logging.error(f"Application Error: {custom_err}")
            raise custom_err
        except Exception as e:
            # Log any other unexpected errors
            logging.error(f"Unexpected Error: {e}")
            raise e
        
        else:
            # Executes only if NO exceptions were raised
            self._save_to_history(num1, operator, num2, result)
            return result
            
        finally:
            # Always runs, ensuring cleanup or completion acknowledgments if needed
            pass

    def _save_to_history(self, num1: float, operator: str, num2: float, result: float):
        """Appends a successful calculation to the history text file."""
        timestamp = datetime.datetime.now().strftime("%Y-%m-%d %H:%M:%S")
        record = f"[{timestamp}] {num1} {operator} {num2} = {result}\n"
        with open(self.HISTORY_FILE, "a") as f:
            f.write(record)

    def get_history(self) -> str:
        """Reads and returns the calculation history."""
        try:
            with open(self.HISTORY_FILE, "r") as f:
                return f.read()
        except FileNotFoundError:
            return "History file not found."


# ==========================================
# 3. REPORT GENERATOR CLASS
# ==========================================

class ReportGenerator:
    """Analyzes history and error logs to generate analytics reports."""
    
    @staticmethod
    def generate_analytics():
        """Parses files to calculate totals and find the most common error."""
        total_calculations = 0
        total_errors = 0
        error_counts = {}

        # Count successful calculations
        if os.path.exists(SecureCalculator.HISTORY_FILE):
            with open(SecureCalculator.HISTORY_FILE, "r") as f:
                # Subtract 1 to account for the header line
                lines = f.readlines()
                total_calculations = max(0, len(lines) - 1)

        # Parse error log file
        if os.path.exists("calculator_errors.log"):
            with open("calculator_errors.log", "r") as f:
                for line in f:
                    total_errors += 1
                    # Extract error type dynamically from the log string
                    if "DivisionByZeroError" in line or "divide a number by zero" in line:
                        err_type = "DivisionByZeroError"
                    elif "InvalidOperatorError" in line or "Unsupported operator" in line:
                        err_type = "InvalidOperatorError"
                    elif "ValueError" in line:
                        err_type = "ValueError (Invalid Input)"
                    else:
                        err_type = "Other/Unknown Error"
                    
                    error_counts[err_type] = error_counts.get(err_type, 0) + 1

        # Determine the most common error
        most_common_error = "None"
        if error_counts:
            most_common_error = max(error_counts, key=error_counts.get)

        # Print the Analytics Dashboard
        print("\n=================================")
        print("    ANALYTICS REPORT DASHBOARD    ")
        print("=================================")
        print(f" Total Successful Calculations : {total_calculations}")
        print(f" Total Logged Errors          : {total_errors}")
        print(f" Most Common Error Type       : {most_common_error}")
        if most_common_error != "None":
            print(f" Occurrences of Top Error     : {error_counts[most_common_error]}")
        print("=================================\n")


# ==========================================
# 4. USER INTERFACE & INPUT VALIDATION
# ==========================================

class CalculatorApp:
    """Handles the application loop, menus, and user input validation."""
    
    def __init__(self):
        self.calc = SecureCalculator()

    def get_validated_float(self, prompt: str) -> float:
        """Forces the user to enter a valid numeric value, logging failures."""
        while True:
            try:
                return float(input(prompt))
            except ValueError:
                print("❌ Invalid input! Please enter a valid real number.")
                logging.error("User Input Error: ValueError - Non-numeric string entered.")

    def run(self):
        """Runs the main menu-driven loop."""
        while True:
            print("\n--- SECURE CALCULATOR PRO ---")
            print("1. Perform Calculation")
            print("2. View Calculation History")
            print("3. View Error Report (Analytics)")
            print("4. Exit")
            
            choice = input("Select an option (1-4): ").strip()

            if choice == '1':
                print("\n--- New Calculation ---")
                num1 = self.get_validated_float("Enter first number: ")
                operator = input("Enter operator (+, -, *, /): ").strip()
                num2 = self.get_validated_float("Enter second number: ")

                try:
                    result = self.calc.calculate(num1, operator, num2)
                    print(f"✅ Result: {result}")
                except CalculatorError as ce:
                    print(f"❌ Calculation Failed: {ce}")
                except Exception:
                    print("❌ An unexpected system error occurred.")

            elif choice == '2':
                print("\n--- Calculation History ---")
                print(self.calc.get_history())

            elif choice == '3':
                ReportGenerator.generate_analytics()

            elif choice == '4':
                print("Thank you for using Secure Calculator Pro. Goodbye!")
                break
            else:
                print("❌ Invalid menu option. Please select between 1 and 4.")

if __name__ == "__main__":
    app = CalculatorApp()
    app.run()
