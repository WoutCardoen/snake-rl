# Snake RL
One sentence: a Q-learning agent that learns to play Snake, built with Pygame.

## How it works
- **State:** what does the agent "see"? (e.g. danger ahead/left/right, food direction, current direction)
- **Actions:** what can it do? (straight / left / right?)
- **Rewards:** what does it get for eating food, dying, or a normal step?
- **Learning:** Q-table, plus your learning rate, discount factor and how epsilon decays.

## Files
- `snake_env.py`: the game environment
- `agent.py`: the Q-learning agent
- `train.py`: training loop

## Run it
pip install -r requirements.txt
python train.py

## Results
I trained the agent for 3,000 games on a 20x20 grid. In the first 100 games it moves almost randomly and scores less than 1 on average. In the last 1,000 games it scores about 30 on average, with a best game of 75.
