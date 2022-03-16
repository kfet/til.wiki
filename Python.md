## Python TIL records

See [kfet's TIL](../kfet's-TIL)

## Data Classes

```python
from dataclasses import dataclass

@dataclass
class BaseNode:
    value: str

@dataclass
class Node(BaseNode):
    left: BaseNode
    right: BaseNode
```