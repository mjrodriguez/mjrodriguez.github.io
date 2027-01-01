---
title: Bike Route Planner
summary: A macOS app that plans bike routes and loops around San Diego County, and learns which roads I like from my past rides.
order: 2
---

I ride road and mountain bikes, and I wanted a planner that knows which roads I like. Bike Route Planner is a macOS desktop app, written in C++ and Qt, that plans routes on [OpenStreetMap](https://www.openstreetmap.org) maps. It is in early development and covers San Diego County.

*Screenshots coming soon.*

{% comment %} TODO: add screenshots. Put images in assets/. Use a route that does not start at home, and hide the ride heatmap. {% endcomment %}

## What it does

- **Routes for different goals:** choose the safest, shortest, flattest or hilliest way.
- **Familiar or new roads:** prefer roads I ride often, or look for ones I have never ridden.
- **Loops:** pick a starting point and a length, and get a ride that ends where it began.
- **Stops:** find water, bathrooms, coffee, convenience stores and pizza. On long loops, the app suggests where to refill water.
- **Ride heatmap:** see where I ride most, from Garmin Connect or from FIT and GPX files.
- **Export:** save a route as a GPX file.

## How it works

The app has its own routing engine, so it finds routes on the Mac without a routing server. A separate tool turns OpenStreetMap roads and elevation data into a compact road map file. The engine then searches that map, weighing things like bike lanes, busy roads and climbing according to the chosen goal.

Ride history stays on the Mac. The app uses it to work out which roads are familiar and which are new.
