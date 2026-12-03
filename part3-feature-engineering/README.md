# 🧩 Part 3: Feature Engineering | Airbnb NYC Price Analysis

**Dynamic Price Recommendation for Airbnb Hosts** · Stage 3 of 7 · by **Shailesh Pawar**
🔗 [LinkedIn](https://linkedin.com/in/shaileshpawar-cse) · 💻 [GitHub](https://github.com/Shailesh-Pawar-18)

> ⬅️ Previous: [Part 2: SQL Analysis](../part2-sql/) · ➡️ Next: Part 4: Machine Learning

## 🎯 Goal
Turn the cleaned data and the SQL findings into **model-ready features** for price prediction, without leaking information from the test set.

A model cannot read a listing title, a review date or a pair of coordinates the way a host does. Part 2 showed where price differences come from. This notebook turns those findings into numbers a model can learn from.

## 🔁 Input and Output

| | |
|---|---|
| **Input** | MySQL database `airbnb_db`: `listings` JOIN `hosts` (48,631 rows × 16 columns), built in Part 2 |
| **Output** | `data/featured_airbnb.csv` (48,631 rows × 25 columns, target = `price`) |
| **Notebook** | [`Part_3_Feature_Engineering.ipynb`](Part_3_Feature_Engineering.ipynb) |

## 🗺️ Workflow (8 steps)

| Step | What happens |
|---|---|
| 1 | Load `listings` JOIN `hosts` from MySQL into pandas |
| 2 | Validate the round trip: shape, data types, nulls, duplicate ids, price range |
| 3 | Title features: length, word count and four keyword flags |
| 4 | Review features: `has_reviews` and `days_since_last_review` |
| 5 | Location feature: distance to Times Square |
| 6 | Host and availability features |
| 7 | Minimum-nights bucket |
| 8 | Drop raw columns, validate the final file and save it |

## ✅ Step 2: Round-Trip Validation
The data moved from MySQL to pandas without loss. All six checks passed:

- Shape is 48,631 × 16, matching the end of Part 1
- Data types are correct
- Only `last_review` has nulls
- No duplicate listing ids
- Price range is $10 to $1,000
- 9,911 listings have zero reviews, and exactly 9,911 have a null review date, so a missing date means "never reviewed"

## 🧱 The 14 Engineered Features

| Group | Feature | How it is built |
|---|---|---|
| Title | `name_length` | Number of characters in the listing title |
| Title | `name_word_count` | Number of words in the title |
| Title | `luxury_word` | 1 if the title has luxury, luxurious, penthouse, townhouse, mansion or designer |
| Title | `premium_space_word` | 1 if the title has loft, duplex, triplex, terrace or garden |
| Title | `airport_word` | 1 if the title has jfk, lga or airport |
| Title | `budget_word` | 1 if the title has budget, cheap, affordable, tiny or bargain |
| Reviews | `has_reviews` | 1 if `number_of_reviews` is above 0 |
| Reviews | `days_since_last_review` | Days from the last review to the snapshot date **2019-07-08**; never-reviewed listings get **3,024** (the maximum) |
| Location | `distance_to_center_km` | Haversine distance to Times Square (40.7580, -73.9855) |
| Host | `is_power_host` | 1 if the host has more than one listing |
| Host | `host_listings_log` | `log1p` of the host listing count (skew 7.92 → 3.28) |
| Availability | `no_availability` | 1 if `availability_365` = 0 |
| Availability | `full_availability` | 1 if `availability_365` = 365 |
| Stay length | `min_nights_bucket` | 0 = 1 to 3 nights, 1 = 4 to 29 nights, 2 = 30 or more nights |

## 📊 Key Findings

| Finding | Result |
|---|---|
| Strongest engineered feature | `distance_to_center_km`, **r = -0.312** with price |
| Luxury-word titles | **$234** average vs **$135** for the rest |
| Premium-space titles | **$198** vs **$136** |
| Airport-word titles | **$83** vs **$142** |
| Budget-word titles | **$76** vs **$142** |
| Never-reviewed listings | **$162.46** average vs **$135.90** for reviewed ones |
| Power hosts | **$131.13** vs **$146.55**, matching SQL Q1 exactly |
| No-availability listings | $127.36 vs $149.13 |
| Full-availability listings | $182.76 vs $140.22 |
| Minimum-nights buckets | Average $138 (short), $144 (medium), $156 (long) |
| Weak signals | `name_length` (r = 0.095) and `min_nights_bucket` (r = 0.042) |

**3 of the top 5 price signals are engineered features:** `distance_to_center_km` (0.312), `luxury_word` (0.203) and `premium_space_word` (0.149). The other two are original columns: `longitude` (0.259) and `calculated_host_listings_count` (0.131).

## 🛡️ Design Rules
- **Stateless features only.** Every feature is a fixed formula on a row's own values. Encoding, scaling, target-based features and the train/test split are left for Part 4, so nothing leaks from the test set.
- **Create first, drop once.** The five raw columns (`id`, `host_id`, `host_name`, `name`, `last_review`) are dropped only in the last section, so the notebook runs cleanly from top to bottom.
- **Left out on purpose.** `365 - availability_365` is exactly collinear with an existing column, and `is_no_review` is the opposite of `has_reviews`. Neither adds information.
- **Fixed constants.** The snapshot date (2019-07-08) and the fill value (3,024 days) are fixed numbers, so the same logic can be reused in the deployed app.

## 📦 Final File Check

| Check | Result |
|---|---|
| Shape | 48,631 × 25 (24 features + `price`) |
| Nulls | 0 |
| Infinite values | 0 |
| Text columns left for Part 4 to encode | 3: `neighbourhood_group`, `neighbourhood` (221 values), `room_type` |

## ▶️ How to Run
1. Run Part 2 first, so the `airbnb_db` database exists in MySQL.
2. Install the requirements from the repo root:
   ```bash
   pip install -r requirements.txt
   ```
   Part 3 needs `pandas`, `numpy`, `sqlalchemy`, `pymysql`, `matplotlib` and `seaborn`.
3. Open `Part_3_Feature_Engineering.ipynb` and replace `YOUR_PASSWORD` in the first code cell with your own MySQL password. Never commit a real password.
4. Run it with **Restart & Run All**. It creates `data/featured_airbnb.csv`.

## 📁 Files in This Folder
```
part3-feature-engineering/
├── README.md
├── Part_3_Feature_Engineering.ipynb
├── Airbnb_NYC_Feature_Engineering.pptx
└── Airbnb_NYC_Feature_Engineering.pdf
```

## ⚠️ Limitations
- The keyword lists were chosen after seeing price differences in the SQL analysis, so they are domain-inspired, not fully blind.
- `availability_365 = 0` cannot tell "fully booked" from "blocked by the host".
- Review features (`has_reviews`, `days_since_last_review`) do not exist for a brand-new listing, which matters for the final price recommendation app.
- Differences by keyword or flag are associations, and part of each gap comes from location and room type.
- Correlation only measures straight-line links, so it is a check, not the rule for selecting features. Part 4 feature importance makes the final call.

## 🔜 Next: Part 4, Machine Learning
Split the data first, encode the text columns inside a pipeline, train many regression models (one section per model), tune the best ones with cross-validation, compare them fairly, and save the winner for deployment.

---
**Shailesh Pawar** · 🔗 [LinkedIn](https://linkedin.com/in/shaileshpawar-cse) · 💻 [GitHub](https://github.com/Shailesh-Pawar-18)
⭐ If you find this useful, star the repo and follow along for Chapter 4!
