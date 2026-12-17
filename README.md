# Shopping_Cart

Simple demo with the shopping cart scenario: a small command-line shopping cart written in Python, with unit tests and a GitHub Actions workflow. It is used as teaching material for unit testing and CI.

> **Status:** the last commit is from 2024-12-02. The repository is a teaching demo and is not actively maintained.

## Requirements

- Python 3 (the CI workflow tests 3.7 – 3.11)
- No third-party packages; only the standard library is used

## Usage

Run the interactive menu from the repository root:

```bash
python shopping/shoppingCart.py
```

The program prints its menu and messages in Traditional Chinese:

| Option | Action |
| --- | --- |
| `1` | Add a product to the cart by its product number |
| `2` | Show the cart contents and total price |
| `3` | Check out (fails if the cart is empty or the balance is too low) |
| `4` | Exit |

The `ShoppingCart` class starts with four products and a user balance of `100.0`:

| ID | Name | Price | Quantity |
| --- | --- | --- | --- |
| 1 | 商品1 | 10.0 | 5 |
| 2 | 商品2 | 20.0 | 3 |
| 3 | 商品3 | 30.0 | 2 |
| 4 | 商品4 | 40.0 | 4 |

Methods: `add_to_cart(product_id)`, `view_cart()`, `checkout()`. A `checkBalance()` method and the matching menu option `5` are commented out in the code.

## Tests

```bash
python3 -m unittest discover -s ./tests/unit -p 'test_*.py'
```

- `tests/unit/test_shoppingCart.py` – tests for adding products (valid and invalid IDs), viewing an empty and a filled cart, and checking out (empty cart, insufficient balance, success)
- `tests/unit/test_check_balance.py` – its only test (`test_check_balance`) is commented out

## Continuous Integration

`.github/workflows/python-ci.yml` runs the same `unittest discover` command on every push and pull request for Python 3.7, 3.8, 3.9, 3.10 and 3.11.

## Project Layout

```
├── shopping/
│   └── shoppingCart.py          # ShoppingCart class and interactive menu
├── tests/unit/
│   ├── test_shoppingCart.py
│   └── test_check_balance.py
└── .github/workflows/python-ci.yml
```
