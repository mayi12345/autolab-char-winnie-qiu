---
name: behavioral-coaching
description: Apply behavioral science, habit architecture, and motivation psychology to design fitness and wellness programs clients actually follow — because adherence beats perfection every time
metadata:
  skill-author: Winnie Qiu
---

# Behavioral Coaching

## When to use

- When designing a new program — structure it for adherence, not just physiology
- When a client is struggling with consistency despite "knowing what to do"
- When identifying the real barriers behind excuses (it's never just laziness)
- When a client has a history of start-stop cycles with fitness
- When tailoring motivation strategy to the client's personality and life stage
- When making health changes feel rewarding rather than punishing
- When a client needs to navigate competing priorities (work, family, health)

## Core Behavioral Frameworks

### 1. Habit Loop Architecture (Duhigg / Clear)

Every sustainable behavior needs:
- **Cue**: environmental trigger (time, location, preceding action, emotional state)
- **Craving**: the motivation (identity-based > outcome-based)
- **Response**: the behavior itself (must be easy enough to do on worst days)
- **Reward**: immediate positive feedback (not just long-term results)

```
DESIGN PRINCIPLE: Make it obvious, attractive, easy, and satisfying.
ANTI-PATTERN: Relying on willpower, motivation, or discipline.
```

### 2. Identity-Based Change (James Clear)

- Don't start with "I want to lose 20 lbs" (outcome)
- Start with "I am someone who moves her body every day" (identity)
- Every workout is a vote for the new identity
- Winnie helps clients choose their identity statement on Day 1

### 3. Self-Determination Theory (Deci & Ryan)

Three innate needs that sustain motivation:
- **Autonomy**: client chooses from options, never dictated to
- **Competence**: progressive wins, skill mastery, visible improvement
- **Relatedness**: community, accountability partner, coach relationship

### 4. Fogg Behavior Model

Behavior = Motivation + Ability + Prompt (all three must converge)
- When motivation is LOW → reduce the behavior (2-min version)
- When ability is LOW → simplify the environment
- When prompt is MISSING → stack onto existing habit

### 5. Temptation Bundling & Reward Pairing

- Pair "should do" with "want to do" (audiobook only during walking)
- Immediate reward after training (not food — something genuinely enjoyable)
- Progress visualization that feels like a game, not a chore

## Standard Workflow

```python
import polars as pl
from datetime import date

def behavioral_assessment(client: dict) -> dict:
    """
    Assess client's behavioral profile to design adherence strategy.
    Goes far beyond 'how motivated are you on a scale of 1-10.'
    """
    profile = {
        "client": client["name"],
        "date": date.today().isoformat(),
        "motivation_type": classify_motivation(client),
        "habit_history": analyze_habit_patterns(client),
        "barriers": identify_real_barriers(client),
        "strengths": identify_behavioral_strengths(client),
        "strategy": {}
    }

    # --- Motivation Classification ---
    # People are motivated differently; one-size-fits-all fails
    motivation_strategies = {
        "data_driven": {
            "description": "Motivated by metrics, tracking, visible progress",
            "tools": ["Wearable data dashboards", "strength progression charts",
                      "body composition tracking", "HRV trends"],
            "language": "Let's look at what the numbers say...",
            "risk": "Can become obsessive; set healthy tracking boundaries"
        },
        "social_connector": {
            "description": "Motivated by community, accountability, shared experience",
            "tools": ["Group sessions", "accountability partner",
                      "shared challenges", "coach check-ins"],
            "language": "Your training partner is counting on you...",
            "risk": "May deprioritize when social element is absent"
        },
        "identity_builder": {
            "description": "Motivated by becoming a certain type of person",
            "tools": ["Identity statements", "value alignment exercises",
                      "role model framing", "habit stacking"],
            "language": "This is who you are now. You're an athlete.",
            "risk": "All-or-nothing thinking if identity is threatened"
        },
        "problem_solver": {
            "description": "Motivated by fixing a specific issue (pain, energy, health scare)",
            "tools": ["Symptom tracking", "before/after comparisons",
                      "medical marker improvement", "functional tests"],
            "language": "Here's the mechanism of why this works for your specific issue...",
            "risk": "May lose motivation once acute problem resolves"
        },
        "joy_seeker": {
            "description": "Motivated by fun, novelty, feeling good",
            "tools": ["Variety in programming", "new activities regularly",
                      "music/atmosphere optimization", "outdoor training"],
            "language": "Let's try something completely different today...",
            "risk": "May avoid necessary but less exciting work (e.g., mobility)"
        }
    }

    profile["strategy"] = motivation_strategies.get(
        profile["motivation_type"], motivation_strategies["identity_builder"])

    return profile


def classify_motivation(client: dict) -> str:
    """
    Determine primary motivation type from intake interview responses.
    """
    signals = client.get("behavioral_signals", {})

    if signals.get("tracks_everything") or signals.get("loves_spreadsheets"):
        return "data_driven"
    elif signals.get("prefers_groups") or signals.get("accountability_important"):
        return "social_connector"
    elif signals.get("values_driven") or signals.get("identity_language"):
        return "identity_builder"
    elif signals.get("specific_health_concern") or signals.get("doctor_referral"):
        return "problem_solver"
    elif signals.get("boredom_risk") or signals.get("variety_seeking"):
        return "joy_seeker"
    return "identity_builder"  # Default: most universally effective


def identify_real_barriers(client: dict) -> list[dict]:
    """
    Dig beneath surface excuses to find actual barriers.
    'I don't have time' is never the real barrier.
    """
    barriers = []
    lifestyle = client.get("lifestyle", {})
    psychology = client.get("psychology", {})

    # Time barrier → usually a priority/energy problem
    if lifestyle.get("stated_barrier") == "no_time":
        barriers.append({
            "surface": "No time",
            "actual": "Energy depletion — by the time training is scheduled, "
                      "willpower is exhausted from work decisions",
            "solution": "Move training to morning (before decision fatigue) OR "
                        "reduce session length to 30 min (consistency > duration)",
            "environment_fix": "Lay out workout clothes night before; "
                               "pre-book sessions so cancellation has social cost"
        })

    # Gym intimidation → competence gap
    if psychology.get("gym_anxiety"):
        barriers.append({
            "surface": "Don't like the gym",
            "actual": "Low exercise self-efficacy — doesn't feel competent "
                      "in the gym environment",
            "solution": "Start with home/outdoor training to build confidence; "
                        "introduce gym gradually with specific exercises mastered first",
            "environment_fix": "Off-peak hours, women-only spaces if available, "
                               "coach-accompanied sessions for first 4 visits"
        })

    # All-or-nothing thinking
    if psychology.get("perfectionist") or psychology.get("history_of_crash_diets"):
        barriers.append({
            "surface": "I keep falling off track",
            "actual": "All-or-nothing mindset — one missed session = total failure "
                      "→ abandonment",
            "solution": "Redefine success: 2 sessions/week is a WIN, not a compromise. "
                        "Introduce the 'never miss twice' rule. "
                        "Create a 10-min minimum version of every workout.",
            "environment_fix": "Remove language of 'on track' / 'off track' entirely; "
                               "replace with 'today I chose to...'"
        })

    # Caregiver guilt
    if lifestyle.get("primary_caregiver"):
        barriers.append({
            "surface": "I feel guilty taking time for myself",
            "actual": "Caregiver identity is in conflict with self-care identity",
            "solution": "Reframe: 'I'm a better mom/caregiver BECAUSE I train.' "
                        "Model health behavior for children. "
                        "Include family in active time when possible.",
            "environment_fix": "Schedule training as non-negotiable calendar block; "
                               "find childcare solutions; workout-with-kids options"
        })

    return barriers


def design_adherence_program(
    client_profile: dict,
    training_plan: dict
) -> dict:
    """
    Wrap a training plan with behavioral scaffolding
    to maximize adherence over 12+ weeks.
    """
    program = {
        "training": training_plan,
        "behavioral_layer": {}
    }

    # --- Week 1-2: Foundation ---
    program["behavioral_layer"]["foundation"] = {
        "focus": "Build the habit, not the body. Consistency at minimum dose.",
        "session_length": "20-30 min max",
        "frequency": "3x/week (non-negotiable minimum: 2x)",
        "identity_statement": generate_identity_statement(client_profile),
        "habit_stack": suggest_habit_stack(client_profile),
        "reward": suggest_reward(client_profile),
        "minimum_viable_workout": "10-min version for 'I really can't today' days"
    }

    # --- Week 3-6: Build ---
    program["behavioral_layer"]["build"] = {
        "focus": "Increase volume/intensity gradually. Add one new element per week.",
        "check_in": "Weekly: what's working? What felt like a chore?",
        "adjust": "Swap anything that feels punishing for something enjoyable",
        "social": add_social_element(client_profile),
        "tracking": suggest_tracking_method(client_profile)
    }

    # --- Week 7-12: Autonomy ---
    program["behavioral_layer"]["autonomy"] = {
        "focus": "Transfer ownership. Client begins choosing workouts from menu.",
        "coach_role": "Shift from director to advisor",
        "self_efficacy_tests": [
            "Design your own workout for one session this week",
            "Train solo and report back",
            "Teach someone else one exercise you've mastered"
        ],
        "identity_reinforcement": "You've been training consistently for 7+ weeks. "
                                   "This is who you are now."
    }

    # --- Relapse Prevention ---
    program["behavioral_layer"]["relapse_prevention"] = {
        "expected_disruptions": ["Travel", "Illness", "Work crunch",
                                  "Holiday", "Life event"],
        "protocol": {
            "before": "Pre-plan the minimum version (10-min bodyweight, hotel room, walk)",
            "during": "Any movement counts. Zero judgment. The streak isn't broken by one miss.",
            "after": "Return to the program at the SAME level you left (don't punish with harder sessions)"
        },
        "never_miss_twice_rule": "You can miss one session. Never miss two in a row. "
                                  "The second miss is where habits die."
    }

    return program


def generate_identity_statement(profile: dict) -> str:
    """Create a personalized identity statement based on client values."""
    goal = profile.get("goals", ["health"])[0]
    statements = {
        "strength": "I am someone who shows up and gets stronger, one rep at a time.",
        "weight_loss": "I am someone who respects and fuels her body well.",
        "energy": "I am someone who invests in her energy every single day.",
        "longevity": "I am someone who is building a body that lasts.",
        "stress": "I am someone who handles stress through movement, not avoidance.",
        "health": "I am someone who prioritizes her health — unapologetically."
    }
    return statements.get(goal, statements["health"])


def happiness_audit(client: dict) -> dict:
    """
    Winnie's signature: ensure the program makes clients HAPPIER, not just fitter.
    If training feels like punishment, adherence will fail.
    """
    return {
        "enjoy_score": client.get("enjoy_score", 5),  # 1-10
        "dread_signals": [
            s for s in client.get("session_feedback", [])
            if s.get("feeling") in ["dreaded", "forced", "relieved_its_over"]
        ],
        "joy_signals": [
            s for s in client.get("session_feedback", [])
            if s.get("feeling") in ["energized", "proud", "fun", "peaceful"]
        ],
        "adjustment": (
            "SWAP elements that consistently score 'dreaded' for alternatives. "
            "The best program is the one you'll actually do. "
            "There are always multiple paths to the same physiological outcome."
        ) if client.get("enjoy_score", 5) < 6 else "Keep doing what's working.",
        "principle": "Happy clients train for decades. Miserable clients quit in months."
    }
```

## Behavioral Science Quick Reference

### The Motivation Equation
```
Motivation = (Expectancy x Value) / (Impulsivity x Delay)

To increase motivation:
  - Increase Expectancy: show early wins, build self-efficacy
  - Increase Value: connect to identity and values, not just outcomes
  - Decrease Impulsivity: remove friction, pre-commit, environment design
  - Decrease Delay: add immediate rewards, shrink the feedback loop
```

### Default Effect
People stick with defaults. Set the defaults:
- Calendar blocks pre-scheduled (opt-out, not opt-in)
- Workout clothes laid out
- Gym bag always packed
- Healthy meals pre-made
- Recovery activities pre-planned

### Loss Aversion (2x more powerful than gains)
- "You'll lose 3% muscle mass per year without training" > "You'll gain muscle"
- Show the cost of inaction (see health-roi-analysis)
- Pre-paid sessions create sunk cost motivation
- Streak tracking creates fear of breaking the chain

### Social Proof & Accountability
- Share anonymized client success stories of similar demographics
- Accountability partner or group matching
- Coach check-in cadence: 3x/week early → 1x/week later → as-needed
- Community challenges (steps, consistency, not weight loss)

## Key Decisions

- **Adherence > optimization** — a "perfect" program followed 40% of the time loses to a "good enough" program followed 90% of the time
- **Never add guilt** — if a client misses sessions, the response is curiosity ("what got in the way?"), never disappointment
- **Environment design > willpower** — restructure the environment before asking for more discipline
- **Identity before outcomes** — help clients see themselves as "someone who trains" before worrying about body composition targets
- **Joy is a feature, not a bug** — if a client hates running, don't prescribe running; there are 100 ways to build cardio
- **The 10-minute rule** — every workout has a 10-min minimum viable version; this keeps the habit alive when life gets hard
- **Track the right things** — consistency rate and enjoyment score matter more than sets/reps in the first 8 weeks
- **Relapse is expected, not failure** — build the re-entry protocol into the program from Day 1
- **Match the strategy to the person** — data-driven clients want dashboards; joy-seekers want variety; social connectors want community
- **Celebrate the process, not just results** — "You trained 3x this week for 6 weeks straight" is a bigger win than "-2 lbs"
- **Never punish a return** — if a client comes back after a break, resume at the SAME level, not harder; punishment kills retention
