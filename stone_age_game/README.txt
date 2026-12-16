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
cadence_stone_age_brain_v2.npz
cadence_stone_age_brain_v2_backup.npz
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

THE BRAIN
Brain.compose(18, 11, actor_gamma=0.995, actor_keep=0.8, actor_entropy=0.02,
              apical=0.1, recall=False)
The comments beside these lines in main.py say what each setting is for. The
brain has no teacher and learns from every decision of every life. Keep it
learning: the same brain with its learning switched off lives one to five days.

THE REWARD
What each decision did for the body: the drop in its need deficit (hunger,
warmth, energy and health, each squared below full, times ten), and -10 at
death. --reward game brings the first version's rewards back.

ONE CHANGE TO THE WORLD
EAT, CRAFT_FIRE, CRAFT_SPEAR and BUILD_SHELTER happen once a decision. The game
runs the chosen action on every frame, about 33 times a decision, so EAT used to
eat every food at once.

THE END OF A LIFE
end_of_life() pays the last decision with brain.learn(reward, [True], last_view).
brain.step(..., done=[True]) would choose once more on the dying view, and the
next life would be paid for that choice.

WATCH A TRAINED BRAIN
python main.py --out trained
trained/ holds a brain after 200 lives. It goes on learning there.

HEADLESS RUNS (no window, as fast as the machine allows)
python main.py --headless --fresh --lives 125 --max-days 10 --seed 1 --out runs/s1
python main.py --out runs/s1
The first line raises a brain in 20 to 35 minutes on one core. The second opens
the window on it.

Each life is one line of runs/<name>/cadence_stone_age_lives.jsonl:
days, nights, cause (STARVATION, HYPOTHERMIA, EXHAUSTION or ALIVE_AT_CAP),
reward, decisions and the count of each action. The world, the decision
interval and the rewards are those of the window; the step is a fixed 1/60 s.

--policy random | scripted | qlearn
        uniform random play, a hand-written reference, or a tabular
        Q-learner on a coarse grid of the same observation (a conventional
        learner on the same rewards, for comparison)
--options '{"actor_entropy": 0.0}'
        extra Brain.compose options as JSON
--space
        the brain holds a map of what Cadence has seen within 300 px
        (cadence.space.map, read as a sense)
--rest 20
        20 lessons of rest each morning (with recall_consolidation)
--reward game --fixed-rewards
        the first version's rewards, an at-once action once a decision and a
        safe sleep paid once, when energy reaches 88

READINGS
Sixteen fresh brains (seeds 36 to 51), a cap of 10 days a life:
- every one came to live 20 of 25 lives to the cap: 2 by life 50, 8 by life 75,
  15 by life 100, all 16 by life 125;
- from there to life 200 they lived 1,770 of 1,825 lives to the cap. Cold ended
  33 of the others, bad health 16, hunger 6.
References on the same world and rewards, a cap of 10 days:
- the scripted player lives every life to the cap;
- random play ends at about 1.7 days;
- Q-learning lives 66% of its lives to the cap after 1,000 lives (five seeds).

LIVES OF MORE THAN A MONTH
Without the cap, five of these brains lived 33 to 51 days a life. Most of those
lives (51 of 60) ended by health with every other need met: raw meat costs 4
health, cooked meat gives 3 back, and the game counts cooked meat without ever
making any. To let the fire cook, put this above "if cooked_meat > 0:" in EAT:

        if raw_meat > 0 and distance_to_fire() < 130:
            raw_meat -= 1
            cooked_meat += 1

With it the same brains lived 20 of 22 lives to 100 days.
