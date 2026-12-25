# RFC: A Dabbawala-Inspired Delivery Network

> **Status:** Draft for discussion  
> **Scope:** A small simulation of one-way lunch deliveries

## Preface

In Mumbai, a home cooked lunch can reach someone at work even if the courier who picks it up has never been to their office. One *dabbawala* collects the lunchbox, or *dabba*, from a home and takes it to a railway station. There, *dabbawalas* read the markings on the box and sort it with others bound for the same station. After the train ride, another *dabbawala* who knows the destination neighbourhood takes it to the right office.

What makes this journey interesting for distributed systems is how the couriers divide up what they need to know. A sorter needs to recognize the destination station. The courier on the last leg needs to know the building and floor. The markings on the box and the train timetable help them coordinate across those handoffs.

Inspired by Sara Roncaglia’s account of Mumbai’s dabbawalas, this project explores how far that local knowledge can take a message through a network. The simulator lets us change the timetable or limit what each courier can carry and see where deliveries break down. The digital receipts below are our own design for tracking responsibility across handoffs.

## Motivation

Suppose a late train brings a lunchbox to a station just as the next courier fills the last spot in their basket. Who stays responsible for the box, and how do they decide whether to wait or find another route?

We propose a simulator to test whether couriers can meet delivery deadlines using local information and confirmed handoffs, without a central dispatcher tracking every lunchbox.

## Proposed Design

Each lunchbox represents a message with a unique ID, a destination and a deadline. Dabbawalas are mobile agents: they carry boxes, read labels and decide whom to hand them to next. Stations are meeting points. Trains provide scheduled rides with limited space.

Each agent knows its own workload, the timetable and what nearby agents tell it. For the first experiment, an agent can carry up to 35 boxes. This is an adjustable assumption, not a universal rule. Later we can limit how many distinct addresses an agent knows, separately from how many boxes it can carry.

## Handoff Rule

Sending a box does not end the sender’s responsibility. The next agent must accept it and confirm the handoff. We call this custody transfer.

Suppose **A** offers box **#42** to **B**:

1. If **B** is full, **A** keeps the box and waits or tries another courier.
2. If **B** has room, **B** records the ID, accepts the box and sends a receipt.
3. If the receipt goes missing, **A** asks about **#42** again.
4. **B** can repeat the receipt without accepting a second box.
5. A missing receipt alone does not authorize **A** to send another copy down a different route.

A handoff receipt means another courier accepted responsibility. Only the intended recipient can confirm final delivery.

## First Experiment

Start with one transfer station, two couriers and an office. Run the same deliveries twice: once with a fixed timetable and once with unpredictable delays but the same average travel time. Keep capacity and routing rules unchanged.

Measure:

- The fraction of lunches delivered on time
- Missed connections
- Duplicate deliveries

Trace one lost receipt by hand: the box should reach the office once, and **A** should eventually learn that **B** accepted it if communication recovers.

## Open Questions

- If B is full, when should A wait rather than try a different route?
- When should a *mukadam* step in to coordinate across groups?
- Would knowing other stations’ queues improve on-time delivery enough to justify the extra messages?

## Background

- Sara Roncaglia, Feeding the City, chapter 3 — the inspiration for the simulator. The handoff rules above are proposed design choices.
- RFC 4838, Delay-Tolerant Networking Architecture — scheduled connections and custody transfer.

## Terminology

- *Dabba* — a lunchbox or food container.
- *Dabbawala* — a person who collects, transports and delivers lunchboxes in Mumbai; *dabbawalas* is the plural form.
- *Mukadam* — a supervisor or coordinator who helps organize a group of *dabbawalas*.
