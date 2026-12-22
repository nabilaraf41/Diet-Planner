# FuelGauge: BMI calculator and diet planner

A one-page web app that works out your BMI, shows it on a gauge, and turns it into a daily calorie target with macros and a sample day of meals. Plain HTML, CSS and JavaScript in a single file.

**Try it: https://nabilaraf41.github.io/Diet-Planner/**

![BMI calculator with the gauge](docs/calculator.png)

## What it does

- **BMI calculator:** metric or imperial (your numbers are converted when you switch), an animated SVG gauge and a colour-matched category.
- **Diet planner:** pick activity level, goal and diet preference, and get calories, protein, carbs and fat for the day.
- **Sample day:** four meals for a balanced, vegetarian or high-protein diet, with the calories split between them.
- **Private:** everything runs in your browser. Nothing you type is sent or saved.

![Daily targets and a sample day](docs/diet-plan.png)

## How it calculates

| Step | Formula |
|---|---|
| BMI | weight (kg) ÷ height (m)² |
| Calories at rest (BMR) | Mifflin-St Jeor: 10 × kg + 6.25 × cm − 5 × age, then + 5 (male) or − 161 (female) |
| Maintenance calories | BMR × activity level (1.2 to 1.9) |
| Goal | 15% less to lose weight, 15% more to gain |
| Macros | 30% protein, 40% carbs, 30% fat (high-protein: 40 / 32 / 28) |

The categories are the World Health Organization's adult ranges, so the app only works from age 18. It won't make a weight-loss plan for someone who is already underweight.

## Run it

Download `index.html` and open it. There's nothing to install.

To put your own copy online, fork the repo, then go to **Settings → Pages**, choose "Deploy from a branch", `main` and `/ (root)`.

## Good to know

This is a learning project and gives general estimates, not medical advice. Talk to a doctor or dietitian before changing your diet, especially with a medical condition.
