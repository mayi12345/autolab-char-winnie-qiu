---
name: health-roi-analysis
description: Quantify the return on investment for health and fitness interventions by modeling productivity gains, medical cost avoidance, longevity extension, and quality-of-life improvements — speak the language of busy professionals and founders
metadata:
  skill-author: Winnie Qiu
---

# Health ROI Analysis

## When to use

- When a client hesitates on investing time/money in fitness ("I'm too busy", "is it worth it?")
- When comparing intervention options (personal training vs. group class vs. solo gym vs. recovery tech)
- When building a business case for corporate wellness or executive health programs
- When clients need to see the numbers to commit — founders, executives, and data-driven professionals
- When designing a long-term health investment strategy (what to prioritize at 35 vs. 45 vs. 55)
- When showing clients the cost of inaction (the "do nothing" scenario)

## ROI Framework: The 5 Returns

Health interventions generate returns across 5 measurable dimensions:

### 1. Productivity Return
- Energy levels and cognitive performance (measured via self-report + wearable HRV)
- Sick days avoided per year
- Deep work hours gained (better sleep = better focus = fewer hours wasted)
- Decision quality improvement (reduced cortisol = clearer thinking)

### 2. Medical Cost Avoidance
- Chronic disease prevention: Type 2 diabetes ($9,600/yr avg cost), cardiovascular disease ($18,953/yr), osteoporosis fractures ($30-40k per hip fracture)
- Medication reduction or avoidance (statins, antidepressants, sleep aids, pain meds)
- Reduced specialist visits, imaging, lab work
- Insurance premium impact (some plans reward fitness engagement)

### 3. Longevity Extension (Healthspan, Not Just Lifespan)
- Physical activity: +3-7 years life expectancy (dose-dependent)
- Strength training: 10-17% reduced all-cause mortality (2x/week minimum)
- Maintaining muscle mass after 40: delays disability by 10-15 years
- VO2max improvement: each 1 MET increase = 12% reduction in mortality

### 4. Quality of Life Return
- Pain-free movement (can you play with your kids/grandkids?)
- Confidence and body image
- Sleep quality improvement (monetary value: better sleep = $2,000-5,000/yr in productivity)
- Mood and stress resilience (exercise = evidence-based anxiolytic and antidepressant)

### 5. Compounding Career Return
- Executive presence and energy in high-stakes situations
- Resilience during company scaling, fundraising, crises
- Modeling health leadership (founder health → company culture)
- Networking and social capital from fitness community

## Standard Workflow

```python
import polars as pl

def calculate_health_roi(
    client: dict,
    intervention: dict,
    time_horizon_years: int = 5
) -> dict:
    """
    Calculate comprehensive ROI for a health intervention.

    Args:
        client: age, income, current_health_status, risk_factors
        intervention: type, cost_monthly, hours_per_week, duration_months
        time_horizon_years: how far out to project returns
    """
    annual_cost = intervention["cost_monthly"] * 12
    time_cost = intervention["hours_per_week"] * 52 * (client["hourly_value"])
    total_annual_investment = annual_cost + time_cost

    # --- Productivity Return ---
    productivity = {
        "sick_days_avoided": estimate_sick_day_reduction(
            client["current_sick_days"], intervention["type"]),
        "sick_day_value": client.get("daily_rate", client["income"] / 260),
        "focus_hours_gained_weekly": estimate_focus_gain(intervention["type"]),
        "focus_hour_value": client.get("hourly_value", client["income"] / 2080),
    }
    productivity["annual_return"] = (
        productivity["sick_days_avoided"] * productivity["sick_day_value"] +
        productivity["focus_hours_gained_weekly"] * 48 * productivity["focus_hour_value"]
    )

    # --- Medical Cost Avoidance ---
    medical = estimate_medical_savings(
        client["age"],
        client.get("risk_factors", []),
        intervention["type"],
        time_horizon_years
    )

    # --- Longevity Value ---
    longevity = {
        "expected_years_gained": estimate_longevity_gain(
            intervention["type"], client["age"]),
        "value_per_healthy_year": client.get("qaly_value", 100_000),
    }
    longevity["total_value"] = (
        longevity["expected_years_gained"] * longevity["value_per_healthy_year"]
    )

    # --- Quality of Life (harder to quantify, estimated) ---
    qol = {
        "sleep_improvement_value": 3000 if intervention["type"] in [
            "strength", "combined", "yoga"] else 1000,
        "mood_improvement_value": 2500,
        "pain_reduction_value": estimate_pain_savings(client),
    }
    qol["annual_return"] = sum(qol.values())

    # --- Totals ---
    total_annual_return = (
        productivity["annual_return"] +
        medical["annual_savings"] +
        qol["annual_return"]
    )
    roi_pct = ((total_annual_return - total_annual_investment)
               / total_annual_investment * 100)

    return {
        "investment": {
            "financial_annual": annual_cost,
            "time_cost_annual": round(time_cost),
            "total_annual": round(total_annual_investment),
            "total_over_horizon": round(total_annual_investment * time_horizon_years)
        },
        "returns": {
            "productivity": productivity,
            "medical_avoidance": medical,
            "longevity": longevity,
            "quality_of_life": qol,
            "total_annual": round(total_annual_return),
            "total_over_horizon": round(total_annual_return * time_horizon_years)
        },
        "roi_annual_pct": round(roi_pct),
        "payback_period_months": round(total_annual_investment /
                                        (total_annual_return / 12), 1),
        "cost_of_inaction": estimate_inaction_cost(
            client, time_horizon_years),
        "bottom_line": format_bottom_line(
            roi_pct, total_annual_return, total_annual_investment)
    }


def estimate_sick_day_reduction(current_days: int, training_type: str) -> float:
    """Research-backed: regular exercisers take 40-50% fewer sick days."""
    reduction_rates = {
        "strength": 0.35, "cardio": 0.40, "combined": 0.45,
        "yoga": 0.25, "walking": 0.30
    }
    rate = reduction_rates.get(training_type, 0.30)
    return round(current_days * rate, 1)


def estimate_medical_savings(age: int, risk_factors: list,
                              training_type: str, years: int) -> dict:
    """
    Estimate cumulative medical cost avoidance based on
    risk factor modification through exercise.
    """
    annual_savings = 0
    details = []

    risk_reductions = {
        "type2_diabetes": {"prevalence_cost": 9600, "risk_reduction": 0.58,
                           "triggers": ["prediabetic", "family_diabetes", "obesity", "sedentary"]},
        "cardiovascular": {"prevalence_cost": 18953, "risk_reduction": 0.35,
                           "triggers": ["hypertension", "high_cholesterol", "family_cvd", "smoking"]},
        "osteoporosis": {"prevalence_cost": 5000, "risk_reduction": 0.40,
                         "triggers": ["postmenopausal", "low_bmd", "family_osteoporosis", "thin_frame"]},
        "depression": {"prevalence_cost": 4500, "risk_reduction": 0.26,
                        "triggers": ["depression_history", "anxiety", "burnout", "isolation"]},
        "back_pain": {"prevalence_cost": 2800, "risk_reduction": 0.33,
                       "triggers": ["desk_worker", "back_pain", "poor_posture"]},
    }

    for condition, data in risk_reductions.items():
        overlap = set(risk_factors) & set(data["triggers"])
        if overlap:
            # Weighted by number of matching risk factors
            weight = min(len(overlap) / len(data["triggers"]), 1.0)
            savings = data["prevalence_cost"] * data["risk_reduction"] * weight
            annual_savings += savings
            details.append({
                "condition": condition,
                "risk_factors_present": list(overlap),
                "annual_savings": round(savings)
            })

    return {
        "annual_savings": round(annual_savings),
        "cumulative_savings": round(annual_savings * years),
        "details": details
    }


def estimate_inaction_cost(client: dict, years: int) -> dict:
    """
    The cost of doing nothing — the number that closes the sale.
    Not fear-mongering; just math.
    """
    age = client["age"]
    risk_factors = client.get("risk_factors", [])

    # Muscle loss after 30: ~3-8% per decade, accelerating after 50
    muscle_loss_decade = 0.05 if age < 50 else 0.08
    # VO2max declines ~10% per decade without training
    vo2_decline_decade = 0.10

    return {
        "muscle_mass_loss_pct": round(muscle_loss_decade * (years / 10) * 100, 1),
        "vo2max_decline_pct": round(vo2_decline_decade * (years / 10) * 100, 1),
        "projected_sick_days_increase": round(client.get("current_sick_days", 5) * 1.5),
        "chronic_disease_probability_increase": estimate_disease_probability(
            age, risk_factors, years),
        "estimated_medical_costs": estimate_medical_savings(
            age, risk_factors, "none", years)["cumulative_savings"],
        "disability_risk": "Moderate" if age + years > 65 else "Low",
        "message": f"In {years} years without intervention, you're looking at "
                   f"significant muscle loss, reduced cardiovascular capacity, "
                   f"and substantially higher disease risk. The question isn't "
                   f"whether you can afford to train — it's whether you can "
                   f"afford not to."
    }


def format_bottom_line(roi_pct: float, annual_return: float,
                        annual_investment: float) -> str:
    """The one-liner for the executive summary."""
    if roi_pct > 300:
        return (f"For every $1 invested in your health, you get ${round(annual_return/annual_investment, 1)} back. "
                f"This is one of the highest-ROI investments you can make — "
                f"better than most stock portfolios.")
    elif roi_pct > 100:
        return (f"{round(roi_pct)}% annual ROI. Your health investment pays for itself "
                f"and then some. The returns compound with age.")
    else:
        return (f"Even at a modest {round(roi_pct)}% ROI, the non-financial returns — "
                f"energy, mood, pain-free living, longevity — make this a no-brainer.")
```

## Presentation Templates

### For Founders & Executives
```
YOUR HEALTH P&L
===============
Annual Investment:     $X,XXX (training) + $X,XXX (time value)
Annual Returns:        $XX,XXX
  - Productivity:      $X,XXX (fewer sick days, sharper focus)
  - Medical avoided:   $X,XXX (disease prevention)
  - Quality of life:   $X,XXX (sleep, mood, energy)
ROI:                   XXX%
Payback period:        X.X months

COST OF INACTION (5-year):  $XX,XXX + declining healthspan
```

### For Busy Professionals
```
THE MATH IS SIMPLE
==================
3 hours/week of training = 156 hours/year
You'll gain back: ~200 hours in productivity (better focus, fewer sick days)
Net time GAINED: 44 hours/year — training literally gives you MORE time.
Plus: you'll feel better, sleep better, and live longer.
```

## Key Decisions

- **Always run the ROI analysis for hesitant clients** — numbers close more than motivation
- **Use the client's own income/hourly rate** to make it personal and concrete
- **Never fear-monger** — present the "cost of inaction" factually, not emotionally; the data is alarming enough on its own
- **Include time cost honestly** — acknowledge the hours invested, then show the hours gained back
- **QALY value default: $100,000/year** — this is the standard health economics benchmark; adjust based on client's actual preferences
- **Compound framing**: emphasize that health returns compound — a 40-year-old who starts training is not just buying today's gains but 30+ years of compounding healthspan
- **Compare to other investments** the client makes — if they wouldn't hesitate to spend $15k on business coaching, why hesitate on the one asset that makes all others possible?
- **Update the ROI at every checkpoint** — showing improving returns reinforces adherence
