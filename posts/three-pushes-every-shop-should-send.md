---
title: "The three push notifications every shop app should send"
date: 2026-12-07
description: The abandoned cart, the second look, and the win-back. When to send each, who should get it, and how to tell whether it worked.
---

Most shop apps send push notifications the way a shop puts up a banner: a sale, to everyone, at
whatever time someone remembered to press send. Some of those land. Most get swiped away, and a few
cost you an uninstall.

The pushes that earn their keep are different. They're sent to one person, because of something
that person did, at a moment when it's still relevant. Three of them are worth setting up before
anything else.

## 1. The abandoned cart

**Who:** someone who added something to their cart and didn't buy it.

**When:** a while later, not straight away. A reminder a few minutes after someone leaves the app
often reaches them while they're still deciding, or still comparing prices in another tab. A
reminder a couple of hours later reaches them when they've moved on, and the cart is a pleasant
surprise rather than a nag. Try two hours and measure it (more on that below).

**The rule that matters:** check again before sending. If they came back and bought in the meantime,
the push must not go. "You left something in your cart" after a purchase is the fastest way to look
careless.

**What it says:** the product, by name. "Your Cotton Kurta is still in your cart" beats "Don't
forget your cart!" every time.

## 2. The second look

**Who:** someone who keeps coming back to the same product without adding it to the cart. Say, they
viewed it three times this week.

**Why:** that's someone who wants it and is hesitating. Price, size, delivery time: something is in
the way.

**When:** the day after their last look, at a sensible hour.

**What it says:** something that answers the hesitation. That it's back in their size, that delivery
to their city is two days, that it's the last few. Only say what's true; a made-up "only 2 left!"
teaches people to ignore you.

## 3. The win-back

**Who:** someone who bought from you before and hasn't bought anything since. Thirty days is a
reasonable start; for a grocery app it's shorter, for furniture much longer. Pick the gap that's
unusual for your shop.

**Why:** your past buyers already trust you with their money. Bringing one back costs far less than
finding someone new.

**What it says:** something new since their last visit, or something related to what they bought
before. A discount works, but use it sparingly: send one every time, and people learn to wait for it.

## The rules that apply to all three

**Quiet hours, in their timezone.** Nothing at 3am. And it has to be *their* 3am: a shop in Dhaka
with customers in London should hold a 9pm send until London's morning.

**A frequency cap.** Even good pushes become noise if someone gets four in a day. Decide a weekly
limit per person, and let it override everything else.

**Let people mute a kind of message.** Someone who doesn't want promotions may still want order
updates and cart reminders. Give them a category to switch off rather than an all-or-nothing choice,
and fewer people will turn off notifications altogether.

## How to tell whether they worked

Open rates are the number everyone reports, and they don't tell you much. Someone can open a push and
not buy, or ignore it and buy anyway.

What you want to know is: **did more people buy because of the push?** The way to find out is a
**holdout**: a small, random part of the audience, say one in ten, that matches but doesn't get the
push. Compare how many in each group bought within a few days. If the group that got the push bought
more, the difference is what the push earned. If not, change the timing or the message, and test
again.

## Setting them up in Harkstar

These three are exactly what Harkstar is built for, from one SDK:

- **Events** from your app (`add_to_cart`, `product_view`, `purchase`) show up in your dashboard in
  seconds, and the same events drive the pushes.
- **Segments** by behaviour: "added to cart and didn't purchase", "viewed the same product three
  times this week", "purchased before, but not in the last 30 days".
- **Triggered campaigns** that send a set time after an event, and only if the person still matches
  when the time comes.
- **Quiet hours** in each person's own timezone, **frequency caps** and **muted categories**, on every
  send and every plan.
- **Results** for every campaign: opens, and the conversions that followed. A one-off campaign can also
  hold back a control group, to show the lift it caused.

People who haven't signed in can count too: switch a campaign to include guests, and a guest who
abandons a cart gets the reminder, then becomes one person with their account when they sign in.

There's a [free plan](/pricing) to start on. Follow the [quickstart](/docs/quickstart), or run one of
the starter apps,
[React Native](https://github.com/HarkstarHQ/harkstar-react-native-starter) or
[Flutter](https://github.com/HarkstarHQ/harkstar-flutter-starter), which have an abandoned-cart push
already wired up.
