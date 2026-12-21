---
comments: 1
id: 4229266
is_dev_challenge: false
published_at: '2026-12-21T20:49:20Z'
reactions: 1
reading_time_minutes: 2
tags:
- datascience
- showdev
- uxdesign
- javascript
title: 🧫 I created an cinematic data-driven artwork from ocean pollution w. Three.js
url: https://dev.to/adriens/i-created-an-cinematic-data-driven-artwork-from-ocean-pollution-w-threejs-3882
---

# ❔ About

Since almost 1 year I built a SDK to scrap ocean pollution data (they are not available as open data nor in an interopational way) for Noumea's beaches :

- Escherichia
- Enterococcus

and keep them preciously on a dedicated GitHub repo : [`adriens/edb-noumea-data`](https://github.com/adriens/edb-noumea-data/)

I said myself :

> Let's be patient, let's maintain the SDK... and one day, when I'll have "enough" data, I'll create something cool and hopeully nerdy.

Well guys... today is the day 🤓

## 🍿 `TL;DR` : Show me!

In my mind I imagined the following thing.

> Let's imagine you're a kind of super-hero who can fly in the sky and see all beaches pollution status... but also see in the past.

That reminded me of [Doctor Manhattan](https://dc.fandom.com/wiki/Jonathan_Osterman_(Watchmen)) who can travel and see all dimensions (space and time) all at once:

> Chronokinetic Perception: He experiences the past, present, and future simultaneously, viewing time as a single map.

[![Image description](https://dev-to-uploads.s3.us-east-2.amazonaws.com/uploads/articles/yffa1vuszghk62w87sbx.png)](https://dc.fandom.com/wiki/Jonathan_Osterman_(Watchmen))

Base on this - let's call it like that - PROMPT, I finally that I wanted to create something : 

- Cool,
- In 3d,
- That people could watch in their couch,
- Interactive (mouse, touch screen, joystick) so anyone can interact with it
- Just display on a TV for example in a surfshop
- In mean time learn about how our environment evolves with time

{% youtube -IE4Tg2EMvw %}

## 📜 How it works

1. Get the data from https://github.com/adriens/edb-noumea-data/
2. Add geolocalization
3. Put geolocalization, timestamps and [`Three.js`](https://threejs.org/) together to build a cinematic experience

## 💡 Unexpected ML ideas that came along

While enjoying the show I learned unexpected things and made me want dig further... always with data.

### 🤗 Improvizaion benefits


At first, while improvising during the video shoot I said : 

> The core idea is to visualize things like Superman could, by flying... but also as being able to go back in time... as going in the future may not be possible... at least with the current data.

Then I realized the following core facts :

1. **Rain has an impact on the water quality** (which is almost sure... even I don't have the data yet)
2. **Considering that rain can be forecasted** from weather services
3. **Considering that I could have access to historical rain data** and pollution levels, then I should be able to to compute a ML model

**👉 Then I should be able to forecast water pollution by site.👈**

So, after the publish of thie article, I'll ask for it to [data.gouv.nc](https://data.gouv.nc/)

### 💭 What to do without rain historical data

Meanwhile, even without rain data it came to my mind that:

> If pollutions may be correlated to rain, then there could/should also be a correlation between pollution levels accross site.

To achieve this I ma have enough data (almost a whole year), and then I'll give it a try.

## 🔭 Next steps

Play with ML and data on Kaggle

## 📑 Resources

- Source code : [`github.com/adriens/edb-noumea-threejs`](https://github.com/adriens/edb-noumea-threejs)
- Demo site : https://adriens.github.io/edb-noumea-threejs/
