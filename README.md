# python-data-3

Object-oriented Python: abstract classes, inheritance, the diamond problem, properties, operator overloading and static methods.

Part 3 of five small Python modules. Docs for all five, with every recorded output and plot, and a browser runner for the pure-Python exercises: https://mlrcbsousa.github.io/python-data-0/

## Run

```sh
pip install -r requirements.txt   # flake8 only
(cd ex00 && python tester.py)
python tests/golden_run.py        # every case below, compared with tests/out/
python tests/golden_run.py --update  # record new outputs
flake8 .
```

Python 3.10 (`.python-version`); CI runs the cases and flake8 on every push.

## Cases

| Exercise | Command | What it shows |
| --- | --- | --- |
| `ex00` | `python tester.py` | an abstract Character and a Stark that implements it; the abstract class cannot be built |
| `ex01` | `python tester.py` | Baratheon and Lannister with their own `__str__` and `__repr__`, and a class method constructor |
| `ex02` | `python tester.py` | a King that inherits from both families, with properties for eyes and hair |
| `ex03` | `python tester.py` | a vector calculator overloading +, -, * and /, refusing division by zero |
| `ex04` | `python tester.py` | static methods: dot product, vector sum and difference |

Outputs are in `tests/out/`; plots that `plt.show()` would open are saved to `tests/out/figures/`.

Personal learning project.

## AI usage

An AI assistant helped write the docs, the test runner and recorded cases, and the browser runner; the exercise code is my own.
