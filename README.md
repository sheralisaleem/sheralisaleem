<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="./assets/sher-ali.png" />
  <img src="./assets/sher-ali.gif" alt="Sher Ali Saleem, Lahore, Pakistan" width="1000" />
</picture>

I build **voice agents and business automation** at [Intellivision](https://intellivision.dev/). In my own projects I use AI to recognize hand gestures, compare routing decisions, and model a cricket chase.

**Studying** · Artificial Intelligence at the University of Central Punjab<br>
**Based in** · Lahore, Pakistan<br>
**Connect** · [LinkedIn](https://www.linkedin.com/in/sheralisaleem/) · [Repositories](https://github.com/sheralisaleem?tab=repositories)

## AI projects

### Smart Food Delivery Agents

I compared seven routing agents on 1,000 simulated deliveries with traffic, weather, and missing traffic readings. The context-aware agent reached **96.5% on-time delivery**, compared with **93.2%** for the fixed-rule baseline.

[Benchmark results](https://github.com/sheralisaleem/smart-food-delivery-agents/blob/main/food_delivery_agents/results/benchmark.txt) · [Source and dashboard setup](https://github.com/sheralisaleem/smart-food-delivery-agents)

<details>
<summary>See the benchmark scoreboard</summary>

![Delivery scoreboard showing the on-time rates for all seven routing agents](./assets/delivery-scoreboard.webp)

</details>

### Deep-RPS

I trained a five-block PyTorch CNN from scratch to recognize rock, paper, and scissors. It reached **90.32% validation accuracy** on the Moroney dataset. The webcam demo shows the model's prediction as the player changes gestures.

[Webcam demo](https://github.com/sheralisaleem/rock-paper-scissors-cnn#readme) · [Training notebook](https://github.com/sheralisaleem/rock-paper-scissors-cnn/blob/main/1_Data_and_Training.ipynb)

<details>
<summary>See a live prediction</summary>

![Deep-RPS recognizes a scissors gesture in the webcam feed](./assets/deep-rps-prediction.webp)

</details>

### T20 Cricket Win Predictor

I built a ball-by-ball chase simulator. Enter a match situation, play out the next deliveries, and see how the model updates the chasing team's win probability.

[Demo](https://github.com/sheralisaleem/T20-Cricket-Win-Predictor#demo) · [Model notebook](https://github.com/sheralisaleem/T20-Cricket-Win-Predictor/blob/main/cricket_model.ipynb)

<details>
<summary>See the match simulator</summary>

![T20 match simulator showing the chase score, ball controls, and predicted win probability](./assets/cricket-predictor.webp)

</details>

## Software and data

- **[ShopManager](https://github.com/sheralisaleem/ShopManager)** · Local-first point of sale and customer ledgers for retailers and wholesalers. [Checkout-to-ledger demo](./assets/shopmanager-walkthrough.gif)
- **[Streaming sales analytics](https://github.com/sheralisaleem/realtime-sales-analytics)** · A sales data pipeline built with Kafka and PySpark.
- **[Parallel computing benchmark](https://github.com/sheralisaleem/parallel-compute-benchmark)** · A side-by-side comparison of sequential, pthreads, and OpenMP implementations.
