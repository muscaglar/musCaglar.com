---
title: "Gonville & Caius May Ball: website and app"
date: 2019-07-01
period: "April – July 2019"
summary: "My first app on the App Store: the companion app to the Gonville & Caius May Ball, with live queue times, a map and an AR camera."
kind: tinkering
tags: [Swift, iOS, ARKit, MapKit]
figure: figure.svg
figure_caption: "An invented plan of two courts with food stalls, and the queue at one stall. The app had a map of the grounds and live queue times for the stalls."
cover: walkthrough-1.png
aliases:
  - /posts_odysseyApp
  - /posts_odysseyApp.html
---

Gonville and Caius, a college of the University of Cambridge, holds a [May Ball](https://en.wikipedia.org/wiki/May_Ball_in_Cambridge) every two years. As Systems President, I made the ball's website, with a managed queue and ticketing system to handle purchases. It also showed queue times and an interactive programme.

For guests with iOS devices I made an app, written in Swift. It used MapKit for an interactive map of the college grounds, and ARKit for AR photos with themed props. A separate app let committee members upload queue times, which the guest app showed live. Guests could also set push notification reminders for acts in the programme. In its first week the guest app had over 4,000 impressions and 600 downloads.

![Six screens of the guest app: welcome, AR camera, queue times, college map, music reminders and the entertainment programme.](walkthrough-1.png "The guest app: welcome, AR camera, live queue times, college map, reminders for acts, and the programme.")

![Two screens of the committee app: choosing a stall, then tapping long, medium or short to submit the queue time.](walkthrough-2.png "The committee app: pick a stall, then tap to submit the current queue time.")
