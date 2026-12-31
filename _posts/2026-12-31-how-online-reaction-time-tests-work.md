---
title: "How Online Reaction Time Tests Work, and Why Your Screen Changes the Score"
description: "What a browser reaction time test really measures, how much delay your screen and mouse add, and how to get a score you can compare fairly."
category: tools
order: 4
image:
  path: /assets/img/how-online-reaction-time-tests-work.webp
  width: 1200
  height: 630
  alt: "Green test screen with a cursor next to a stopwatch"
---
Take the same reaction test on a phone, a laptop and a gaming monitor, and you will probably get three different scores. Your brain didn't change between them. A browser test records your reaction plus every delay in the hardware and software around you, then shows the total as a single number.

Once you know where the extra milliseconds come from, the score becomes much more useful.

## What the number contains

A simple visual test shows a colour change and waits for you to click. Between those two moments, all of this has to happen:

<figure><img src="{{ '/assets/img/how-online-reaction-time-tests-work-diagram.webp' | relative_url }}" width="1200" height="495" loading="lazy" decoding="async" alt="Bar showing a reaction score made of screen delay, your reaction and input delay"><figcaption>Only the middle part of the score is you.</figcaption></figure>

1. The browser decides to change the colour and draws a new frame.
2. The screen receives that frame and its pixels change.
3. Light reaches your eye and your brain registers the change.
4. Your brain sends the signal and your finger moves.
5. The mouse, keyboard or touchscreen detects the press.
6. The operating system hands the press to the browser, which stops the timer.

Only steps 3 and 4 are you. The rest is equipment. Laboratory studies use specialised hardware to shrink or measure those equipment delays, while a web page has to live with whatever you own.

This is why results from online tests usually land somewhere between 200 and 300 milliseconds for healthy adults, a little slower than figures measured on lab equipment.

## The timer is the accurate part

People often blame the browser's clock. In practice it is one of the smallest sources of error.

A good test uses `performance.now()`, a clock that only moves forward and isn't affected if your computer corrects its time in the middle of a round. Browsers deliberately round this value slightly as a security measure. Depending on the browser and its settings, that rounding is usually a millisecond or less, which is tiny next to a 250 millisecond reaction.

Here is the core of a test in JavaScript:

```javascript
const box = document.querySelector('#box');
let shownAt = null;
let timer;

function startRound() {
  shownAt = null;
  box.style.background = 'crimson';
  const wait = 2000 + Math.random() * 3000;

  timer = setTimeout(() => {
    requestAnimationFrame((frameTime) => {
      box.style.background = 'limegreen';
      shownAt = frameTime;
    });
  }, wait);
}

box.addEventListener('pointerdown', (event) => {
  if (shownAt === null) {
    clearTimeout(timer);
    console.log('Too early');
  } else {
    console.log(Math.round(event.timeStamp - shownAt) + ' ms');
  }
});
```

Three choices in there affect fairness.

The wait is random, because a fixed delay would let you learn the rhythm and click on the beat. The colour change happens inside `requestAnimationFrame`, which ties the start time to a real screen update. And the code listens for `pointerdown`. A `click` event only fires after the button is released, so a test built on `click` adds the time you spend lifting your finger.

The code still can't see when the pixels lit up. It knows when the browser prepared the frame, and the screen takes over from there.

## What your screen adds

A screen refreshes at a fixed pace, so a change has to wait for the next refresh. Faster screens wait less.

| Refresh rate | Time between refreshes |
|---|---|
| 60 Hz | 16.7 ms |
| 90 Hz | 11.1 ms |
| 120 Hz | 8.3 ms |
| 144 Hz | 6.9 ms |
| 240 Hz | 4.2 ms |

Refresh rate is only part of it. The display also spends time processing the image before showing it, and the pixels need time to change colour. Televisions are the worst offenders because of motion smoothing and picture enhancement. Many add tens of milliseconds until you switch on Game Mode, which turns most of that processing off.

Position plays a small part too. Most screens draw from top to bottom, so on a 60 Hz display something at the bottom can appear over ten milliseconds after something at the top. Keep the test box in the same place if you want to compare rounds.

## What your mouse, keyboard or phone adds

A basic USB mouse reports to the computer 125 times a second, so a press can wait up to 8 milliseconds before it is sent. Gaming mice usually report 1,000 times a second, which cuts that to 1 millisecond.

Physical switches bounce slightly as they close. Firmware filters that out, and on some keyboards the filter delays the press by several milliseconds.

Bluetooth tends to add more delay than a cable or a dedicated wireless dongle, and the delay varies more from press to press. Touchscreens have their own scan rate, and the system needs a moment to work out where your finger landed.

None of these is large. Added together, a phone or a Bluetooth mouse on a 60 Hz screen can easily be 30 milliseconds or more behind a wired mouse on a fast monitor. For many people that is bigger than any improvement they would get from practice.

## Why one attempt tells you very little

Reactions vary from one try to the next, even within a single minute. You might score 215, then 280, then 240 without anything being wrong. Judging yourself on the best of those is flattering but not informative.

Do at least five rounds, and ten if you have the patience. Then use the median, which is the middle value once you sort the results. One distracted round can drag an average up by a lot and barely moves a median.

Throw out any result under about 100 milliseconds. That is faster than a person can see a change and respond to it, so it means you guessed. Athletics uses the same limit: a sprinter who leaves the blocks less than a tenth of a second after the gun is charged with a false start.

## A fair way to compare your scores

If you want to know whether sleep, coffee or practice makes a difference, keep everything else still:

- Use the same device, browser and mouse each time.
- Set the screen to its highest refresh rate, and check that battery saver hasn't lowered it.
- Close video calls, downloads and heavy tabs, since a busy computer can miss frames.
- Do two or three warm-up rounds that you don't count.
- Test at a similar time of day.

Write down the median along with the device you used. A drop from 260 to 245 on the same setup over several days is worth noticing. The same drop after buying a new monitor tells you about the monitor.

If you need somewhere to run your rounds, our own [reaction time test](https://reactiontimestest.com/) runs in the browser with nothing to install.

## What the score can and can't tell you

A simple reaction test measures one narrow thing: how quickly you respond to an event you are already waiting for. Age, tiredness, alcohol and attention all move the result, and that makes it a decent way to see how a bad night affects you.

It predicts less about gaming than many people hope. In a real match you must notice something unexpected, decide what it is and choose a response. That kind of choice reaction takes longer and depends heavily on experience. A strong player with an ordinary score wins because they already guessed where the opponent would appear.

It isn't a medical test either. If your reactions seem to have slowed noticeably in daily life, talk to a doctor. A web page can't account for your screen, let alone your health.

## Getting an honest lower number

The hardware gains come first because they are immediate. Turn on Game Mode on a TV, plug in the mouse, raise the refresh rate, and press with a finger that is already resting on the button.

After that, sleep and focus do most of the work. Practice helps for the first few sessions while you get used to the task, then the improvement flattens out. When that happens, you have found something close to your real baseline, and it's the number to measure everything else against.
