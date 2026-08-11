---
name: code-style
description: Apply Sean Bowman's personal coding standards when reviewing, writing, or critiquing code. Covers camelCase naming, single quotes, triple-single docstrings, class structure, import order, error handling, and language-specific exceptions (Rust and FORTRAN use snake_case).
---

Apply the following personal coding standards consistently. This SKILL.md is the canonical
source of truth for coding standards.

---

## Naming Conventions

| Element | Convention | Example | Exceptions |
|---------|-----------|---------|------------|
| Variables | camelCase | `waveHeight`, `userInputs` | Rust, FORTRAN: snake_case |
| Functions | camelCase | `calculateBuoyancy()` | Rust, FORTRAN: snake_case |
| Classes | PascalCase | `WaveCondition`, `InjectorModel` | |
| Private members | _camelCase | `_validateInputs()`, `_privateVar` | |
| Constants | camelCase | `maxCpuCores`, `sessionTimeout` | NOT SCREAMING_CASE |
| Strings | single quotes | `'EPS'`, `f'value: {x}'` | |
| Docstrings | triple single | `'''...'''` | |
| Units | inline comment | `# [m]`, `# [N]`, `# [m/s]` | |

**Language exceptions:**

- **Rust:** snake_case enforced by compiler (`non_snake_case` warning fires on camelCase)
- **FORTRAN:** snake_case by convention (language is case-insensitive; modern community standard)

---

## Strings

Single quotes for all strings without exception:

```python
foamCore = 'EPS'
message = f'Wave height: {height} m'
```

For strings containing single quotes, prefer escaped single quote over switching to double:

```python
message = 'Can\'t find the file'   # preferred
message = "Can't find the file"     # acceptable fallback
```

Docstrings always use triple single quotes with blank lines inside:

```python
'''

Brief description.

'''
```

---

## Whitespace and Formatting

- Use spaces around assignment operators: `waveHeight = 1.5` not `waveHeight=1.5`
- Line length: 120-character soft limit (readability over strict enforcement)
- Annotate physical quantities with units as inline comments: `self.force = []  # [N]`
- No trailing whitespace at end of lines
- Single blank lines to separate logical sections of code (e.g., between methods, before comments)
- **Never use double (two consecutive) blank lines.** This overrides PEP 8's convention of two
  blank lines before top-level `def`/`class` definitions: use a SINGLE blank line there too. One
  blank line is the maximum anywhere — before function/class definitions, conditionals, or sections.
- Single blank lines between start of file and first line, and between end of file and last line
- Single blank lines between beginning of docstring and first line of text, and between last line of text and closing quotes
- Single blank line between end of function definition and start of docstring/first line of code

---

## File Headers

Every Python file begins with a title comment and a module docstring:

```python
# -- Descriptive File Title -- #

'''

Brief description of this file's purpose.

More detail if needed.

Sean Bowman [MM/DD/YYYY]

'''
```

---

## Class Structure

Organize classes in this order with section break comments:

```python
class ExampleClass:

    '''

    Class docstring describing purpose, inputs, outputs, and typical usage.

    '''

    # -- Constructor -- #
    def __init__(self):

        self.prop1 = []     # [units if physical]
        self.prop2 = 0.0    # [units if physical]

    # -- Private Helper Methods -- #
    def _validateInputs(self) -> None:

        '''

        Validate inputs before calculations.

        '''

        pass

    # -- Public Methods -- #
    def setInputs(self, inputs: dict) -> None:

        '''

        Public method for setting inputs.

        '''

        pass

    def calculate(self) -> float:

        '''

        Main calculation method.

        '''

        pass
```

Section break format (70 chars total):

```python
#----------------------------------------------------------------------#
# -- Section Title -- #
#----------------------------------------------------------------------#
```

Shorter subsection marker:

```python
# -- Subsection Title -- #
```

---

## Method Docstrings

```python
def convertLengthToMillimeters(self, length: float, unit: str) -> float:

    '''

    Converts a length value from a specified unit to millimeters.

    Parameters:
    -----------
    length : float
        The length value to convert
    unit : str
        The unit of the input length ('mm', 'in', 'ft')

    Returns:
    --------
    float : The length value in millimeters

    Examples:
    ---------
    >>> convertLengthToMillimeters(1.0, 'in')
    25.4

    '''
```

---

## Import Organization

```python
# Standard library imports
import os
import sys
from typing import Optional, Dict

# Third-party imports
import numpy as np
import pandas as pd
from scipy.optimize import fsolve

# Local imports
from mypackage.utils import UnitConversions
```

For dual-use modules (run standalone and as package):

```python
try:
    from myutils import helpers          # direct execution
except ImportError:
    from .myutils import helpers         # package import
```

---

## Error Handling

**Input validation** via private `_validateInputs()` method:

```python
def _validateInputs(self) -> None:

    '''

    Validate inputs before calculations.

    Raises:
    -------
    TypeError : If inputs are not the expected type
    ValueError : If inputs are outside valid ranges

    '''

    if not isinstance(self.prop1, (int, float)):
        raise TypeError(f'prop1 must be numeric, got {type(self.prop1).__name__}')

    if self.prop1 < 0:
        raise ValueError(f'prop1 must be non-negative, got {self.prop1}')
```

**Runtime errors** via try-except with specific exceptions:

```python
try:
    result = performCalculation()
except ConvergenceError as e:
    raise ConvergenceError(f'Failed at iteration {i}: {e}') from e
finally:
    cleanupResources()
```

Always catch specific exceptions (not bare `except:`). Use `from e` to preserve traceback.

---

## Type Hints

Always include type hints on function parameters and returns:

```python
def setInputs(self, inputsPath: str | dict, debugMode: bool = False) -> None:
def calculateCrossSection(stationFraction: float) -> float:
```

---

## Streamlit-Specific Conventions

### Width parameter (critical — `use_container_width` is removed)

`use_container_width` was removed after 2025-12-31. Always use the `width` parameter instead:

```python
# CORRECT
st.plotly_chart(fig, width='stretch')       # full container width
st.dataframe(df, width='stretch')           # full container width
st.data_editor(df, width='stretch')         # full container width
st.button('Click', width='stretch')         # full container width
st.image(img, width='content')              # natural width

# WRONG — do not use
st.plotly_chart(fig, use_container_width=True)   # removed
st.dataframe(df, use_container_width=True)       # removed
```

- `width='stretch'` replaces `use_container_width=True`
- `width='content'` replaces `use_container_width=False`
- Applies to: `st.plotly_chart`, `st.dataframe`, `st.data_editor`, `st.image`, `st.button`, and any other widget that accepted `use_container_width`

---

---

## Philosophy

1. Clarity over cleverness: write code that is easy to read and maintain
2. Document the "why": comments explain intent, not what the code literally does
3. Consistency within a file: when editing existing files, match the local style
4. Ask when uncertain rather than guessing at conventions
5. Validate the physics: any code producing a physical result carries a validation statement in its
   module docstring and a re-runnable check under `validation/`. See `model-validation`.

---

## No reader-directed artifacts in deliverables

Code (and any generated final product) must contain only content that belongs in the artifact
itself. **Exclude anything written as a message from Claude to the user** — the conversation in the
chat window already carries that.

- No "Note for you:", "next steps for you", "you should run…", "let me know if…", hand-off
  summaries, or status/meta-commentary about the implementation in docstrings, comments, or code.
- Docstrings and comments are for any future developer reading the code: describe the *why*,
  behavior, and constraints — not a recap of the chat or instructions aimed at the user.
- Setup/usage docs meant for *all* readers (e.g. a README's install steps) are fine; the test is
  audience: written for the end reader of the artifact = keep; written for the user as a reply to the
  conversation = leave it in chat only.

This applies equally to generated reports and any other final product.

### No conversational residue

The rule extends beyond reader-directed notes to any phrasing that only makes sense to someone who
watched the file being written. Comments and docstrings describe the code as it is, not as it changed
during a session.

| Do not write | Write |
| --- | --- |
| `# Now uses an implicit scheme instead of explicit` | `# Implicit scheme: the explicit form is unstable at this CFL` |
| `# Removed the redundant validation call` | (nothing; the call is gone) |
| `# Updated per the new requirement` | `# Chamber pressure limited to 500 psi by the tank MEOP` |
| `'''Refactored version of the original solver.'''` | `'''Newton solver for the mass flow balance.'''` |
| `# TODO from our discussion: add the two-phase branch` | `# TODO: add the two-phase branch for quality < 1` |

A comment containing "now", "no longer", "previously", "as requested", or "was changed to" is almost
always describing a diff rather than the code. Rewrite it to state the current behavior and the
reason for it. Change history belongs in git, not in the source.

Full rule and its prose equivalent: `writing-style`.

---

## Git Commits

- **No co-author attribution.** Never append `Co-Authored-By:` trailers to commit messages.
