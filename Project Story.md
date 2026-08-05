# The Story Behind the Model

### How I built a tool to predict off-plan property appreciation on Yas Island, and what the data was willing to tell me

---

## 1. What This Model Does and Who It Is For

### The benefit in one sentence

Before committing to an off-plan purchase, a buyer can enter the unit's details and receive an estimate of how much that property is likely to appreciate by the time it is built and resold, along with an honest measure of how reliable that estimate is for their specific type of unit.

### Who benefits

**Buyers and investors** comparing launches can see which the historical record favours. When a developer offers a 3 bedroom townhouse at one price and a 4 bedroom villa at another, the model gives a data grounded view of which has historically converted into resale value. Because it returns both a prediction and a typical error for that segment, a portfolio can be weighted toward the segments where outcomes are most predictable, and away from those where the model openly admits it cannot tell.

**Agents and advisors** can replace vague claims with a measured figure and a stated confidence range. Saying "comparable units in this community historically appreciated around 5 percent, with a typical error of plus or minus 2 points" is a far stronger position than "off plan always goes up."

The single most useful output of this project may not be the model at all. It is the finding that the typical unit appreciated far less than market conversation suggests, and that more than a quarter of units resold below their launch price.

### Why it is reliable in this specific area

The model was trained exclusively on transactions from **Yas Island, Abu Dhabi**, and its reliability is a direct consequence of that focus.

| Community | Developments covered |
|---|---|
| **YN7** | Noya Phase 1, Noya Phase 2 (Viva), Noya Phase 3 (Luma) |
| **YN5** | Yas Acres: The Magnolias |
| **YN4** | Yas Acres: The Cedars |
| **YN6** | Yas Acres: The Aspens, The Redwoods |

For these places the model has seen the full journey many times over: how a launch price in a given community and layout translated into a resale price once the community was built and trading.

That depth is why it performs well here and why it should not be pointed elsewhere. A model trained on Yas Island knows what Yas Island does. It has never seen Al Reem Island, Khalifa City or Al Raha Beach, and it would produce a confident looking number for them with nothing behind it. **Narrow scope is the reason the predictions are trustworthy, not a limitation bolted on afterwards.**

### The use case that matters most: new launches in familiar communities

Yas Island is still expanding, and new phases continue to be released in communities the model already understands. This is precisely the situation it is built for.

When a developer announces a new phase in an area with established resale history, an investor faces a decision with no direct evidence, because that specific phase has never been resold. What does exist is the record of how comparable units in the same community, layout and price band performed through their own launch and handover cycle. The model turns that record into a forecast.

Noya Phase 4, Noya Phase 5, The Sustainable City and Yas Riva together hold more than 1,300 launches still awaiting handover. Every one of them sits in a community the model already knows.

The honest boundary belongs alongside the benefit. The model forecasts **new units in communities it already knows**. It does not forecast an entirely new development in a district with no resale history. That distinction was tested directly and is documented in section 7.

---

## 2. The Question Behind It

In Abu Dhabi you can buy a home that does not exist yet.

A developer announces a new community, releases floor plans and a price list, and takes deposits. This is an **off-plan** purchase. Three or four years later the villa is actually built, keys are handed over, and the owner can sell it on the open market as a **ready** property.

The obvious question for anyone considering that purchase: when the building is finished, will it be worth more than I paid?

Everyone has an opinion. Agents quote confident percentages. Forum posts trade anecdotes. But the Abu Dhabi Real Estate Centre publishes every registered property transaction, so the honest answer is sitting in public data if you can get it out.

### The headline answer

A typical off-plan villa or townhouse on Yas Island appreciated by a **median of 1.5 percent** between launch and first resale after handover. The **mean was 5.2 percent**, noticeably higher.

That gap is the most important number in this project. When the average sits well above the middle value, a small group of very strong outcomes is pulling it upward while most units sit far below. The strongest performers appreciated by **more than 40 percent, with the best reaching 47 percent**, and those exceptional cases are what lift the mean. Meanwhile the lower quartile sits at **negative 1.7 percent**, meaning **more than a quarter of units resold below their launch price**, with the worst falling 18 percent.

None of these are annual figures. They are total appreciation across a median holding period of roughly three years.

Both numbers are true and they tell different stories. Quoting the 5.2 percent mean describes an outcome most buyers did not experience. Quoting the 1.5 percent median hides the genuine upside a minority captured. **A buyer needs both: a modest expected outcome, a real chance of a small loss, and a small but genuine possibility of a large gain.**

---

## 3. The Data and How It Was Sorted

The starting point was **10,868 villa and townhouse transactions** in Abu Dhabi between January 2019 and June 2026. Each row is one registered sale, recording the date, property type, bedroom count, location at three levels of detail, built up and plot area, price, price per square metre, and two fields that turned out to be the most important columns in the dataset:

- **Sale type**, either off-plan (under construction) or ready (built)
- **Sequence**, either primary (sold by the developer) or secondary (resold by an owner)

### The problem that shaped everything

> **The registry records transactions, not properties.**

There is no unit number, no plot ID, no serial number saying *this sale and that sale are the same house*.

So when a villa described as "3 bedroom, 166 sqm, Noya Phase 2" appears in 2021 as an off-plan sale and again in 2024 as a ready sale, nothing confirms those are the same house. They might be. They might be two of the four hundred near identical townhouses in that phase.

Measuring appreciation requires pairing a launch to a resale. Without an ID, every pair has to be inferred. That single missing column is the origin of most of what follows.

### Deciding what counts as a valid pair

The two key fields combine into four possibilities, and only two describe the journey worth measuring:

| Combination | What it means | Used |
|---|---|---|
| **Off-plan and Primary** | The developer's original launch sale | Yes, start of the journey |
| Off-plan and Secondary | An investor flipping mid construction | No, not a launch price |
| Ready and Primary | Developer selling a completed unit | No, not a resale |
| **Ready and Secondary** | An owner reselling after handover | Yes, end of the journey |

This mattered more than it appears. My earlier attempts allowed any off-plan sale as the starting point, which meant some "launch prices" were actually investor resales that had already appreciated once. I was measuring a fraction of the journey and calling it the whole thing.

Enforcing the strict rule cut the usable data substantially, but every remaining pair became a genuine developer launch followed by a post handover resale. **Fewer, truer measurements beat more, muddier ones.** That principle drove most decisions in this project.

### Cleaning and pairing

| Removed | Count | Why |
|---|---|---|
| Outside Yas Island | 4,407 | Modelled scope, see section 7 |
| Unclassified layouts | 158 | No bedroom information at all |
| Estate scale plots | 32 | Plot more than 15 times the built up area |

**6,269 clean transactions remained**, comprising 3,464 developer launches and 861 post handover resales. Each launch was then matched to a resale on identical project, community, district and bedroom count, with both area measurements within 1 percent, taking the earliest resale after the launch date. This produced **1,738 candidate pairs**. Proving how many were real came next.

---

## 4. How the Project Evolved

Projects are presented as though they proceeded in a straight line. This one did not.

**It started too broad.** I began wanting to "predict property values," which is a category rather than a question. Narrowing to appreciation between launch and first resale gave the project a measurable target. My first matching attempt then demanded near exact area agreement and produced roughly 340 pairs, too few to train and honestly evaluate a model, so I loosened the tolerance to 1 percent.

**The developer detour.** I expected the developer's identity to matter, so I mapped all eleven project names to their developers: Aldar, Imkan, TDIC, Modon, AMS, Tamouh, SDIC and others. Then I checked how many survived matching. **Two.** Every other developer's communities had not yet reached the resale stage in this data window. A feature with two values, one dominant, teaches a model nothing, so I removed it. Time spent building something you then delete is not wasted, because the deletion is the finding.

**The apartments temptation.** I considered switching to apartments, where more than 50,000 transactions were available. More data usually means a better model. I declined, because the villa question was the one worth answering, and switching datasets to chase a better looking score would have meant abandoning the question to flatter the metric.

**The number that was too good.** The assembled model scored 0.87 on a standard accuracy measure, an outstanding result for a messy real world problem. It was also wrong. Diagnosing why exposed three further data artefacts, and fixing all of them **lowered** the score. Publishing the lower number was the right decision. The 0.87 described quirks in my dataset. What replaced it describes the Yas Island property market.

**Narrowing the geography.** The final significant change was cutting Al Saadiyat Island out of the dataset entirely, for reasons covered in section 7. It cost a small amount of data and improved almost everything else.

---

## 5. Reading the Data: What Relates to What

Before choosing which information the model should learn from, I measured how every numeric field relates to every other one.

![Correlation heatmap of numeric features and appreciation](correlation_heatmap.png)

Each square shows how strongly two measurements move together, from negative 1 to positive 1. Red means they rise together, blue means one rises as the other falls, and pale shades near zero mean they are effectively unrelated. The bottom row matters most, because it shows how each measurement relates to appreciation itself.

### What it revealed

**Bigger units appreciated more.** Built up area shows the strongest positive relationship with appreciation at **0.45**, followed by plot area and price, both at 0.36.

**Cheaper per square metre launches appreciated more.** Price per sqm runs the other way at **negative 0.40**, the strongest negative relationship in the table. An aggressively priced launch leaves more room to rise, and this is also partly mathematical, since launch price per sqm is the denominator of the appreciation calculation.

**Earlier purchases appreciated more**, at negative 0.30, reflecting that units bought earlier had longer to benefit from the market's recovery. Price per sqm and purchase date are themselves correlated at 0.64, which simply says launch prices rose steadily over the period.

**Holding period barely mattered on its own, at negative 0.09.** This was genuinely surprising. Simply waiting longer had almost no linear relationship with a better outcome.

**The size measurements are near duplicates of each other.** Built up area, plot area and price correlate at **0.90 to 0.96**, visible as the solid red block in the top left. They are three ways of describing how big and expensive the property is.

### How this shaped the model

That last observation drove a real decision. When three inputs carry almost the same information, a simple linear model becomes unstable, because it cannot decide which deserves the credit. This is exactly what happened: the linear model was by far the weakest performer, with roughly three times the error of the others. Tree based models handle overlapping information naturally, which is why **XGBoost was ultimately selected**.

The near zero correlation for holding period confirmed a decision already made for a different reason. Holding period cannot be an input regardless, because a buyer does not know on purchase day when they will eventually sell. Finding it carried almost no signal anyway meant excluding it cost nothing.

| Kept as an input | Why |
|---|---|
| Built up area, plot area | Strongest relationship with appreciation |
| Launch price, price per square metre | Captures how aggressively the unit was priced |
| Purchase date | Captures the market cycle at the time of buying |
| Property type, layout | Villa against townhouse, and bedroom count |
| Community, development | Location, at two levels of detail |

| Deliberately excluded | Why |
|---|---|
| Holding period | Unknown at purchase time, and near zero signal |
| Ownership share | Identical on every row, so carries no information |
| Sequence | Constant after the pairing rule |
| District | Constant once the scope narrowed to Yas Island |

---

## 6. Using the Model: What You Provide

The model asks for eight pieces of information, all known at the moment of purchase. Nothing about the future is required, which is what makes it usable as a forecast rather than a retrospective.

| What you enter | Example |
|---|---|
| Community | YN4, YN5, YN6 or YN7 |
| Development | Noya Phase 2 (Viva) |
| Property type | Villa, or townhouse and attached villa |
| Layout | 2, 3, 4 or 5 bedrooms |
| Built up area | 166 sqm |
| Plot area | 202 sqm |
| Launch price | AED 2,216,668 |
| Purchase date | 2022-05-24 |

Price per square metre is calculated internally, so it is not entered separately. Community and development must match, since not every layout exists in every development.

**What comes back:** the predicted appreciation percentage, the resale price that implies in AED, and the typical error for that specific segment. That last figure is part of the answer, not a footnote. A 2 bedroom unit carries a typical error of plus or minus 0.9 percentage points, while a unit in YN6 carries plus or minus 4.8, and the tool flags it as low confidence rather than presenting a number that looks more certain than it is.

If a community or development outside the trained set is entered, the tool refuses to answer rather than returning a confident figure with no evidence behind it. Section 7 of the testing notebook holds a runnable example.

---

## 7. The Challenges, Briefly

### Two identical houses cannot be told apart

Developers build in batches: forty identical 3 bedroom townhouses, same floor plan, same size, same phase. In the registry they are indistinguishable.

Rather than assume my 1 percent area tolerance was sensible, I measured the ambiguity directly. Even demanding **exact** area equality, **76 percent** of launches still matched more than one resale, with a median of six candidates. Tightening the tolerance does not help, because the ambiguity is caused by developers genuinely building identical houses.

**Outcome:** this cannot be solved with the available data, so the model measures appreciation at the level of a *unit type* within a community, not an individual address. Measured and documented rather than quietly ignored.

### An early version was memorising, and I caught it

*This describes a defect in an early build and how it was fixed. The figures for the finished model are in section 9.*

An early version of this model scored 0.87 on a standard accuracy measure, which for a problem this messy was too good to trust. The cause was an evaluation flaw rather than anything wrong with the model itself.

The usual approach holds back a random 20 percent of the data for testing. But my pairs came from only a couple of dozen developments, so a random split put units from the *same* development on both sides of the wall. Since one of the model's inputs is the launch price per square metre, and appreciation is calculated from that same number, the model could effectively look up a development's known resale level and work backwards to the answer. It looked like prediction and was closer to recall.

I confirmed it by splitting the data **by development** instead, so the model was tested on communities it had never seen. The score fell to negative 1.79, worse than simply guessing the average every time. That settled it: the 0.87 was not real.

**What I changed.** Grouped cross-validation was added as a permanent second evaluation, so every result is now reported under both regimes. A mean-predictor baseline was added to every score, so no number is ever quoted without a reference point. The model itself was regularised with shallower trees, subsampling and L1/L2 penalties to reduce its capacity to memorise. The administrative transfers and duplicate rows described elsewhere in this section were removed at the same time.

**Outcome.** The honest within-project figure settled at **0.84 R squared with a mean absolute error of 1.7 percentage points**, which is what the finished model delivers. The inflated 0.87 is gone. The cross-project limitation it exposed is real and permanent, and it is stated plainly wherever the results appear: this model predicts new units in communities it already knows, and it does not predict unfamiliar districts.

### Too few resales to measure a region

This was the most instructive problem in the project, and it produced a rule I would now apply from the start.

Al Saadiyat Island looked like valuable extra coverage. It sat in the dataset, it had launches, it had resales, and it widened the model's geographic reach. But once matching was complete it yielded only **38 usable launch to resale pairs across two communities**, and one of those communities contributed just **three**.

The consequence showed up immediately in the segment breakdown. Held out error on Al Saadiyat reached **10.7 percentage points**, against 2.7 on Yas Island. For most predictions the error was larger than the prediction itself, which makes the answer worthless. Worse, those few dozen rows were contaminating the headline: because error is averaged across all units, a small group of very large misses was dragging the whole model's reported accuracy down.

I removed Al Saadiyat entirely. The dataset lost around 3 percent of its rows, and:

| | With Al Saadiyat | Yas Island only |
|---|---|---|
| Mean absolute error | 3.01 points | **1.85 points** |
| Squared error | 45.4 | **15.1** |
| 5 bedroom segment error | 11.4 points | **4.1 points** |

Squared error fell by two thirds, far more than the average error fell. That difference is the tell: I had not shaved a little off every prediction, I had removed a handful of very large misses. The "5 bedroom villas are unpredictable" finding turned out to be "Al Saadiyat 5 bedroom villas are unpredictable" all along.

**Outcome:** the model covers Yas Island only. This is presented as a scope decision rather than a modelling gain, because that is what it is. **The lesson generalises: a region needs a reasonable number of completed resales before it can be modelled at all.** Coverage on paper is not coverage in practice. A handful of transactions produces an unstable estimate, damages the segments around it, and buys nothing. It is better to model a smaller area properly and say so than to claim a wider reach the data cannot support.

I later turned the same principle into a rule rather than a judgement call: any unit type with fewer than six matched pairs is now dropped automatically, so the standard applies consistently whenever the data is refreshed.

### Sales that were not sales

I found pairs with appreciation of exactly zero, not approximately zero but precisely zero, on resales registered an average of 2.8 years after launch. Prices do not sit motionless for three years and land on the identical figure. These were administrative re registrations filed at the original price, clustered in particular phases, teaching the model that certain projects reliably deliver zero.

**Outcome:** 112 such pairs removed. The apparent flatness was partly an artefact.

### Duplicate rows leaking answers

**83 pairs were exact duplicates**, identical in every field including the answer, created when developers register batches of identical units on the same day. One copy can land in training and its twin in testing, so the model sees the answer during training and is then tested on the same row.

**Outcome:** duplicates removed before splitting.

### A few rows distorting every other number

Numeric values are rescaled to a common range before modelling, so that price in millions and area in hundreds contribute proportionately. That rescaling stretches from the smallest value to the largest, so a single 32,717 sqm plot compressed every genuine villa between 200 and 600 sqm into the bottom 2 percent of the range.

**Outcome:** records with a plot more than 15 times the built up area excluded. Accuracy improved measurably.

---

## 8. What the Data Shows

### Holding longer does not mean earning more

| Holding period | Units | Median appreciation |
|---|---|---|
| 3 months to 1 year | 115 | 1.66 percent |
| **1 to 2 years** | 280 | **4.54 percent** |
| 2 years or more | 1,045 | 0.82 percent |

The 1 to 2 year window, roughly launch through handover, is where gains concentrate. Beyond two years the median falls back below 1 percent.

This runs against the standard advice that property rewards patience. In this dataset the appreciation attaches to the construction and handover event rather than to the passage of time. Once a unit is built and trading as ordinary ready stock, it behaves like ordinary ready stock. It also matches the near zero correlation for holding period seen in the heatmap.

### Appreciation varies enormously by community

| Community | Pairs | Median appreciation |
|---|---|---|
| YN4 (The Cedars) | 178 | 20.6 percent |
| YN6 (Aspens, Redwoods) | 176 | 9.6 percent |
| YN7 (Noya phases) | 892 | 0.5 percent |
| YN5 (The Magnolias) | 194 | 0.0 percent |

A twenty point spread between communities on the same island. This is the signal the model learns from, and it also means any single headline figure for "Yas Island offplan appreciation" conceals a very wide range.

### The model is not equally trustworthy everywhere

| Segment | Typical error |
|---|---|
| 2 bedroom units | plus or minus 0.9 points |
| 5 bedroom units | plus or minus 1.2 |
| 4 bedroom units | plus or minus 2.0 |
| 3 bedroom units | plus or minus 2.1 |
| YN7 | plus or minus 1.0 |
| YN4 | plus or minus 2.0 |
| YN5 | plus or minus 2.2 |
| **YN6** | **plus or minus 4.8** |

The headline accuracy of 1.7 points is an average across all of these. YN6 is the thinnest community in the data, and its error is nearly five times YN7's. The same lesson as Al Saadiyat, on a smaller scale: reliability tracks the number of completed resales available.

---

## 9. Where It Ended Up

The final model predicts appreciation within **1.7 percentage points** on properties it has never seen, about **78 percent more accurate** than guessing the market average, with an R squared of 0.84.

### The full journey in numbers

```
10,868  raw transactions
        restricting to Yas Island and cleaning
 6,269  usable records
        matching launches to resales
 1,738  candidate pairs
        removing transfers, flips, outliers, duplicates, tiny groups
 1,440  verified launch to resale pairs
        across 20 groups in 4 communities
```

### An honest note on fit

The notebook includes a learning curve section that diagnoses the model as **overfitting**: training error sits at 0.91 against validation error of 2.50, a 64 percent gap. Validation performance still holds at 70 percent better than the baseline, so the model is genuinely learning rather than only memorising, but it leans on memorisation more than is ideal. That is a direct consequence of having 20 groups rather than 200.

### What comes next

The binding constraint is **20 groups**, not the algorithm and not the tuning. Every experiment pointed at the same wall. More distinct communities would be worth more than any modelling refinement. As Yas Island continues to deliver new phases, each completed resale cycle adds evidence and widens what the model can responsibly cover.

---

## 10. What This Project Taught Me

**A lower score can be the better result.** My first model scored 0.87 out of 1, and after I found and fixed the flaws in how it was built and tested, the score dropped. It felt like I had made the model worse, but the 0.87 was never real: it came from the model recognising developments it had already seen and reciting their known outcomes, helped along by a few hundred rows that were duplicates or administrative paperwork rather than genuine sales. Strip those away and the score falls, because the easy shortcuts are gone. The lower figure is the one that describes the Yas Island property market, while the higher one described the quirks of my own spreadsheet, and if a buyer is going to rely on a number before committing to a purchase, it has to be the honest one.

**A region needs enough completed resales before it can be modelled.** Al Saadiyat Island had launches, resales and geographic reach, but only 38 usable pairs. That was enough to appear in the dataset and nowhere near enough to estimate from. Its error margin was larger than the predictions themselves, and it dragged down the model's reported accuracy for every other segment. Removing roughly 3 percent of the rows cut squared error by two thirds. Coverage on paper is not coverage in practice, and the honest move is to model a smaller area properly rather than claim a reach the data cannot support.

**Knowing what a model cannot do is part of delivering it.** The most important sentence in this project is not the accuracy figure. It is that the model does not forecast districts it has never seen. Without that, someone would eventually use it for exactly that purpose and be badly misled.
