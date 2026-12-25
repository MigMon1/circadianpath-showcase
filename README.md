# CircadianPath

**An Android app that plans your day around your body clock.**

[Google Play](https://play.google.com/store/apps/details?id=com.anonymous.CircadianPath) · 100+ downloads · 10+ paying subscribers · The code is private. This page explains how it works.

<p>
  <img src="images/timeline.png" alt="Daily timeline with wake-up, exercise, study and sleep blocks" height="400">
  <img src="images/windows.png" alt="Best windows of the day for each activity" height="400">
  <img src="images/stats.png" alt="Weekly stats and streak" height="400">
</p>

## What it does

You answer a few questions about your sleep, light exposure and habits. The app works out whether you are a morning, intermediate or evening type and builds a daily timeline with the best windows for sleep, focus, exercise, meals and sunlight. It sends reminders and tracks your streak.

## From papers to formulas

I read research on circadian rhythms, including work on how natural light sets the human body clock ([Wright et al., 2013](https://doi.org/10.1016/j.cub.2013.06.039)). Then I designed my own simplified model, **without using AI**.

The starting point is DLMO (dim light melatonin onset), the moment in the evening when the body starts releasing melatonin. Measuring it requires lab samples, so the app estimates it from sunset and chronotype:

```
DLMO     ≈ sunset + offset          offset: −60 min (morning type), 0, +60 min (evening type)
Bedtime  = max(DLMO + 2 h, sunset + ½ · (last light exposure − sunset))
Wake-up  = bedtime + desired sleep
```

Other windows build on the same idea:

- **Focus:** two peaks, starting 1.5 h and 9 h after waking, shifted by chronotype
- **Exercise:** based on wake-up time, sunset and chronotype
- **Sunlight:** based on latitude, season and day length

These are heuristics inspired by the research. They have not been clinically validated, and the app is not a medical device.

## Who did what

- **Miguel Mondéjar Felipe:** app logic, research and the circadian model
- **Iván ([@Ivanchini](https://github.com/Ivanchini)), collaborator:** design

## Stack

React Native · Expo · TypeScript · Realm (on-device database) · RevenueCat (subscriptions)

---

[LinkedIn](https://es.linkedin.com/in/miguel-mond%C3%A9jar-felipe-557713362) · contacto@notavia.es
