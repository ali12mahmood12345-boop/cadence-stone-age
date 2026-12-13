CADENCE // STONE AGE SURVIVAL — V1

MISSION
Can the same Cadence brain learn to survive one complete day and night?

LEFT SIDE
A Stone Age survival world containing:
- trees
- rocks
- berry bushes
- rabbits
- day/night cycle
- hunger
- warmth
- energy
- health
- fire
- spear crafting
- shelter building
- sleeping

RIGHT SIDE
A live brain visualization that grows according to measured survival mastery.

IMPORTANT
The growing brain is a visualization of measured mastery.
It is NOT presented as literal physical neural-network size.

CADENCE HIGH-LEVEL ACTIONS
EXPLORE
GATHER_WOOD
GATHER_STONE
PICK_BERRIES
EAT
CRAFT_FIRE
CRAFT_SPEAR
HUNT_RABBIT
BUILD_SHELTER
SLEEP
WARM_UP

BODY CONTROLLER
Cadence chooses the high-level goal.
The game handles low-level movement to the selected target.

PERSISTENT FILES
cadence_stone_age_brain_v1.npz
cadence_stone_age_brain_v1_backup.npz
cadence_stone_age_stats.json
cadence_stone_age_runs.csv

Keep the .npz checkpoint file if you want the same Cadence brain to continue learning.

SETUP
Double-click setup.bat once.

RUN
Double-click run_stone_age.bat.

ESC
Save and quit.

V1 SUCCESS MILESTONE
Cadence independently survives one full night.

HEADLESS RUNS (no window, as fast as the machine allows)
python main.py --headless --fresh --lives 300 --max-days 10 --seed 1 --out runs/default-s1

Each life is one line of runs/<name>/cadence_stone_age_lives.jsonl:
days, nights, cause (STARVATION, HYPOTHERMIA, EXHAUSTION or ALIVE_AT_CAP),
reward, decisions and the count of each action. The world, the decision
interval and the rewards are those of the window; the step is a fixed 1/60 s.

--policy random | scripted | qlearn
        uniform random play, a hand-written reference, or a tabular
        Q-learner on a coarse grid of the same observation (a conventional
        learner on the same rewards, for comparison)
--options '{"actor_entropy": 0.1}'
        extra Brain.compose options as JSON
--space
        the brain holds a map of what Cadence has seen within 300 px
        (cadence.space.map, read as a sense)
--rest 20
        20 lessons of rest each morning (with recall_consolidation)
--fixed-rewards
        an action that happens at once (EAT, CRAFT_FIRE, CRAFT_SPEAR,
        BUILD_SHELTER) happens once a decision, and a safe sleep pays once
        when energy reaches 88. Without it the game runs the chosen action on
        every frame, so EAT eats every food and then pays -0.18 a frame, and
        CRAFT_FIRE pays +1.8 once and -0.06 on each of about 32 later frames.
--reward homeostatic
        the reward is the drop in the body's need deficit over each decision
        (hunger, warmth, energy and health, each squared below full, times
        ten), and -10 at death, in place of the game's shaped rewards

The window plays as before: game rewards, every frame, the Cadence brain.

Readings, 5 seeds each, the last 50 lives, a cap of 10 days:
- the scripted reference survives every life to the cap;
- random play survives the first night and starves at about 1.5 days;
- Q-learning after 1,000 lives: 1% of lives reach the cap on the game's
  rewards (with --fixed-rewards), 46% with --reward homeostatic;
- a Cadence brain composed as the window composes it settles on one or two
  actions whatever it observes (on 0.108 with --fixed-rewards, each seed
  gives one action, a different one per seed, in 96% of its decisions) and
  dies at 1 to 1.5 days; docs/reward.md of Cadence names this hold and the
  settings for long reward lives (actor_entropy=0.1, a tenth of the actor
  step).
