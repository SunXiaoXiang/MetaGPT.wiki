```python
# 定义单个子节点ActionNode
UI_DESIGN_DESC = ActionNode(
    key="UI Design Desc",
    expected_type=str,
    instruction="place the design objective here",
    example="Snake games are classic and addictive games with simple yet engaging elements. Here are the main elements"
    " commonly found in snake games",
)

# 定义完所有ActionNode之后，将其存放在一个List里面
NODES = [
    UI_DESIGN_DESC,
    SELECTED_ELEMENTS,
    HTML_LAYOUT,
    CSS_STYLES,
    ANYTHING_UNCLEAR,
]

# 将上述List的所有子节点传入父节点UI_DESIGN_NODE中
UI_DESIGN_NODE = ActionNode.from_children("UI_DESIGN", NODES)

#执行传入的prompt并获取结果返回，并将结果存储在自身中
ui_describe = await UI_DESIGN_NODE.fill(prompt)

#ActionNode增加单个子节点
def add_child(self, node: "ActionNode"):
    """增加子ActionNode"""
    self.children[node.key] = node

#ActionNode 通过List增加多个子节点
def add_children(self, nodes: List["ActionNode"]):
    """批量增加子ActionNode"""
    for node in nodes:
        self.add_child(node)

#ActionNode 通过List增加多个子节点
@classmethod
def from_children(cls, key, nodes: List["ActionNode"]):
    """直接从一系列的子nodes初始化"""
    obj = cls(key, str, "", "")
    obj.add_children(nodes)
    return obj

```