class MetaGPTAgent:
    def __init__(self):
        self.actions = []
        self.print_index = 0

    def init_action(self, actions):
        """Initialize the actions for the agent."""
        self.actions = actions
        self.print_index = 0  

    def execute_next_action(self):
        if self.current_action_index < len(self.actions):
            action = self.actions[self.print_index]
            action()
            self.print_index += 1

    def has_actions_left(self):
        return self.print_index < len(self.actions)

# Creating an instance of MetaGPTAgent
agent = MetaGPTAgent()

# Defining the actions
def print1(): print(1)
def print2(): print(2)
def print3(): print(3)
def print4(): print(4)
def print5(): print(5)
def print6(): print(6)

agent.init_action([print1, print2, print3])

while agent.has_actions_left():
    agent.execute_next_action()

# Re-initializing with the second set of actions
agent.init_action([print4, print5, print6])

# Executing the second set of actions
while agent.has_actions_left():
    agent.execute_next_action()