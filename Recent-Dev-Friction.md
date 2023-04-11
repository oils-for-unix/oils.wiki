Back to [[Where Contributors Have Problems]]

Summarizing some of [#oil-dev > Dev Friction / Smells](https://oilshell.zulipchat.com/#narrow/stream/121539-oil-dev/topic/Dev.20Friction.20.2F.20Smells)

## 2023-04

### Some global constants are in weird places

To do the C++ translation, we moved some constants from their natural place to say `frontend/consts.py` or `frontend/flag_def.py`.  I would like to move them back at some point.

(There is a lot of code generation -- these files have counterparts `frontend/consts_gen.py` and `frontend/flag_gen.py`.)
