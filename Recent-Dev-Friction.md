Back to [[Where Contributors Have Problems]]

Summarizing some of [#oil-dev > Dev Friction / Smells](https://oilshell.zulipchat.com/#narrow/stream/121539-oil-dev/topic/Dev.20Friction.20.2F.20Smells)

## 2023-04

### Some global constants are in weird places

To do the C++ translation, we moved some constants from their natural place to say `frontend/consts.py` or `frontend/flag_def.py`.  I would like to move them back at some point.

(There is a lot of code generation -- these files have counterparts `frontend/consts_gen.py` and `frontend/flag_gen.py`.)

### RuntimeError exception swallowed at the top level

Came up while implementing `compgen -A builtin` with Chris.

I removed this, so you can more reasily see a stack trace from the Python interpreter.

### Inverted Python import from `asdl/` -> `core/`

This caused a Python traceback due to a circular import, during the "big parser refactoring".  

Solution: duplicate a small `log()` function in ASDL.

The reason it's an inverted dependency is that ASDL is a tool that operates on the OSH interpreter, which includes `core/`.  So it shouldn't import that code too.

Some advice: Run the type checker and unit tests **very often** during refactoring.  I generally do it multiple times a minute.  This way I don't get into a bad state, and build changes on top of it.







