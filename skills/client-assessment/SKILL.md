---
name: client-assessment
description: Comprehensive 7-layer client intake and ongoing assessment integrating physique, hormonal/cycle tracking, lifestyle auditing, work-stress profiling, environmental exposures, and biomarkers to uncover root causes other coaches miss
metadata:
  skill-author: Winnie Qiu
---

# Client Assessment

## When to use

- During initial client intake to build a complete health profile
- When a client hits a plateau and conventional adjustments aren't working
- When correlating symptoms/performance with cycle phase, sleep, stress, or environmental factors
- When reassessing progress at regular checkpoints (every 4-6 weeks)
- When a client presents with complex, multi-factorial health concerns (burnout + hormonal shifts + sedentary work)

## Assessment Framework: The 7 Layers

Most coaches stop at Layer 1-2. Winnie goes through all 7.

### Layer 1: Physique Baseline
- Height, weight, body composition (BF%, lean mass)
- Waist-to-hip ratio, waist circumference
- Resting heart rate, blood pressure
- BMR estimation (Mifflin-St Jeor, adjusted for body comp)
- Posture screen: forward head, rounded shoulders, anterior pelvic tilt, flat feet

### Layer 2: Training History & Movement Quality
- Training age, current program, frequency, modalities
- Injury history, chronic pain patterns
- Movement screen: overhead squat, single-leg balance, hip hinge, thoracic rotation
- Grip strength (longevity biomarker)
- VO2max estimate (step test, talk test, or wearable data)

### Layer 3: Hormonal & Cycle Profile (Women-Specific)
- Menstrual cycle phase tracking (follicular, ovulatory, luteal, menstrual)
- Perimenopause/menopause status (irregular cycles, hot flashes, sleep disruption)
- Thyroid symptoms screen (fatigue, cold intolerance, hair loss, weight resistance)
- Cortisol pattern indicators (morning energy, afternoon crash, second wind at night)
- HRT/birth control usage and implications for training response

### Layer 4: Lifestyle & Habit Audit
- Sleep: duration, quality, consistency, light exposure before bed
- Nutrition: meal timing, macros (rough), hydration, alcohol, caffeine
- Sitting hours per day, commute type, workstation ergonomics
- Screen time, blue light exposure
- Social connection frequency
- Nature exposure / time outdoors

### Layer 5: Work & Stress Profile
- Job type: desk-bound, travel-heavy, shift work, caregiving
- Perceived stress level (PSS-10 scale or simplified)
- Work hours per week, meeting load
- Decision fatigue indicators
- Burnout stage assessment (Maslach dimensions: exhaustion, cynicism, inefficacy)
- Recovery resources: hobbies, downtime, boundaries

### Layer 6: Environmental Exposure Screen
- Home/office air quality (proximity to traffic, mold, ventilation)
- Water source (municipal, well, filtered, bottled — contaminant risk)
- Endocrine disruptor exposure: plastics (BPA/BPS), personal care products, pesticides in food
- Light environment: natural light access, circadian alignment
- Noise exposure (chronic stress pathway)
- Urban heat island / green space access

### Layer 7: Biomarker Integration (When Available)
- Blood panel: CBC, metabolic panel, lipid panel, A1C, fasting insulin
- Hormones: estradiol, progesterone, testosterone (free/total), DHEA-S, cortisol (AM)
- Thyroid: TSH, free T3, free T4, TPO antibodies
- Inflammation: hs-CRP, homocysteine, ferritin
- Vitamin/mineral: D3, B12, folate, magnesium RBC, iron panel
- Longevity markers: ApoB, Lp(a), GlycanAge (if available)

## Standard Workflow

```python
import polars as pl
from datetime import date

def client_intake(client_data: dict) -> dict:
    """
    Process initial intake across all 7 layers.
    Returns comprehensive profile with risk flags and hidden connections.
    """
    profile = {
        "client_id": client_data["name"],
        "date": date.today().isoformat(),
        "age": client_data["age"],
        "goals": client_data["goals"],
        "layers": {},
        "risk_flags": [],
        "hidden_connections": [],
        "priority_actions": []
    }

    # --- Layer 1: Physique ---
    physique = client_data.get("physique", {})
    bmi = physique.get("weight_kg", 0) / (physique.get("height_m", 1.7) ** 2)
    bmr = estimate_bmr(physique, client_data["age"], client_data.get("sex", "F"))
    profile["layers"]["physique"] = {
        "bmi": round(bmi, 1),
        "bmr_kcal": round(bmr),
        "body_fat_pct": physique.get("body_fat_pct"),
        "waist_hip_ratio": physique.get("whr"),
        "resting_hr": physique.get("rhr"),
    }

    # --- Layer 3: Hormonal flags ---
    cycle = client_data.get("cycle", {})
    if cycle.get("irregular") or client_data["age"] >= 40:
        profile["risk_flags"].append({
            "flag": "HORMONAL_TRANSITION",
            "detail": "Irregular cycles or age 40+ — program must account for "
                      "fluctuating estrogen/progesterone affecting recovery, "
                      "sleep, joint laxity, and thermoregulation",
            "action": "Phase training intensity with cycle; prioritize strength "
                      "training for bone density; monitor recovery closely"
        })

    # --- Layer 5: Burnout screen ---
    stress = client_data.get("stress", {})
    if stress.get("work_hours", 0) > 50 or stress.get("burnout_score", 0) > 3:
        profile["risk_flags"].append({
            "flag": "BURNOUT_RISK",
            "detail": f"Work hours: {stress.get('work_hours')}/wk, "
                      f"Burnout score: {stress.get('burnout_score')}/5",
            "action": "Cap training intensity at RPE 6-7 for first 4 weeks; "
                      "prioritize parasympathetic activation (walking, yoga, breathwork); "
                      "do NOT add more stress via HIIT"
        })

    # --- Layer 6: Environmental flags ---
    env = client_data.get("environment", {})
    if env.get("endocrine_disruptor_risk", "low") in ["medium", "high"]:
        profile["risk_flags"].append({
            "flag": "ENDOCRINE_DISRUPTOR_EXPOSURE",
            "detail": "Elevated exposure to BPA/phthalates/pesticides — "
                      "may contribute to estrogen dominance, thyroid disruption, "
                      "and weight loss resistance",
            "action": "Recommend glass/steel containers, clean personal care, "
                      "organic Dirty Dozen produce; support liver detox pathways "
                      "(cruciferous vegetables, adequate fiber, 25-35g/day)"
        })

    # --- Hidden Connections (what other coaches miss) ---
    if (stress.get("afternoon_crash") and
        client_data.get("nutrition", {}).get("lunch_heavy_carbs") and
        env.get("office_no_windows")):
        profile["hidden_connections"].append({
            "finding": "Afternoon crash is multifactorial: high-glycemic lunch + "
                       "no natural light + accumulated decision fatigue",
            "intervention": "Protein-forward lunch, 10-min outdoor walk post-lunch, "
                            "block 2pm meetings when possible"
        })

    if (physique.get("rhr", 60) > 75 and
        stress.get("burnout_score", 0) > 3 and
        client_data.get("sleep", {}).get("hours", 8) < 6.5):
        profile["hidden_connections"].append({
            "finding": "Elevated RHR + burnout + sleep deficit = sympathetic overdrive. "
                       "Adding intense exercise will worsen, not help.",
            "intervention": "4-week nervous system reset: walking, Zone 2 only, "
                            "sleep hygiene protocol, evening magnesium glycinate"
        })

    return profile


def estimate_bmr(physique: dict, age: int, sex: str = "F") -> float:
    """Mifflin-St Jeor equation."""
    w = physique.get("weight_kg", 65)
    h = physique.get("height_cm", 165)
    if sex == "F":
        return 10 * w + 6.25 * h - 5 * age - 161
    return 10 * w + 6.25 * h - 5 * age + 5


def cycle_phase_training(cycle_day: int, cycle_length: int = 28) -> dict:
    """
    Training recommendations by menstrual cycle phase.
    Based on estrogen/progesterone effects on performance and recovery.
    """
    phase_pct = cycle_day / cycle_length

    if phase_pct <= 0.14:  # Menstrual (Day 1-4)
        return {
            "phase": "Menstrual", "energy": "Low-moderate",
            "training": "Gentle movement, yoga, walking, light strength",
            "nutrition": "Iron-rich foods, magnesium, anti-inflammatory",
            "avoid": "Max-effort lifting, HIIT, new PRs",
            "why": "Estrogen and progesterone at lowest point"
        }
    elif phase_pct <= 0.5:  # Follicular + Ovulatory
        return {
            "phase": "Follicular / Ovulatory", "energy": "HIGH — peak window",
            "training": "Heavy strength, HIIT, skill work, PR attempts",
            "nutrition": "Higher carbs tolerated, protein for MPS",
            "avoid": "Wasting this window on only steady-state cardio",
            "why": "Rising estrogen enhances MPS, pain tolerance, motivation"
        }
    elif phase_pct <= 0.85:  # Luteal
        return {
            "phase": "Luteal", "energy": "Moderate, declining",
            "training": "Moderate strength (hypertrophy ranges), steady-state",
            "nutrition": "+100-300 kcal/day, higher fat needs, hydrate more",
            "avoid": "Caloric restriction, fasting, extreme heat training",
            "why": "Progesterone raises core temp, slightly catabolic"
        }
    else:  # Late Luteal / PMS
        return {
            "phase": "Late Luteal / Premenstrual", "energy": "Low",
            "training": "Deload, mobility, swimming, walking",
            "nutrition": "Anti-inflammatory (omega-3, turmeric, ginger)",
            "avoid": "Guilt about reduced intensity — this IS the program",
            "why": "Both hormones dropping — serotonin dips, cravings peak"
        }


def progress_checkpoint(baseline: dict, current: dict, weeks: int) -> dict:
    """
    4-6 week checkpoint comparing objective metrics + subjective well-being.
    """
    tracked = ["weight_kg", "body_fat_pct", "waist_cm", "resting_hr",
               "grip_strength_kg", "sleep_quality", "energy_score",
               "stress_score", "squat_1rm_kg", "mood_score"]
    deltas = {}
    for m in tracked:
        if m in baseline and m in current:
            change = current[m] - baseline[m]
            deltas[m] = {
                "baseline": baseline[m], "current": current[m],
                "change": round(change, 2),
                "trend": classify_trend(m, change)
            }
    return {
        "weeks_elapsed": weeks,
        "improving": [k for k, v in deltas.items() if v["trend"] == "improving"],
        "needs_attention": [k for k, v in deltas.items() if v["trend"] == "stalled"],
        "deltas": deltas
    }
```

## Key Decisions

- **Always do the full 7-layer assessment on intake** — shortcuts here mean missed root causes
- **Cycle-sync training for all menstruating clients** — non-negotiable; the single biggest differentiator from generic programming
- **Screen for burnout BEFORE adding training load** — exercise is a stressor; HIIT on a burned-out client is harmful
- **Environmental factors are real variables** — endocrine disruptors, light exposure, air quality directly affect hormones, inflammation, recovery, and body composition
- **Reassess every 4-6 weeks** with objective metrics AND subjective well-being — both matter equally
- **Never ignore the data-lifestyle mismatch** — if metrics say one thing and client reports another, the answer is usually in Layers 4-6
- **Grip strength + resting heart rate** are the two most underrated longevity biomarkers — always track
- **Posture screen is mandatory for desk workers** — most "shoulder pain" and "back pain" is postural, not structural
