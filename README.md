# Mohd Suleman Aqdam

**B.Tech student · Machine learning & cloud infrastructure**  
[LeetCode](https://leetcode.com/u/Aqdamsuleman/) · [Repositories](https://github.com/AqdamSuleman?tab=repositories)

I like taking systems apart to see how they work. In Python, that meant writing a tokenizer one merge at a time. In Kubernetes, it meant deliberately triggering server errors to see whether my monitoring setup would catch them.

## Featured projects

### [TinyReach · Offline voice-guided object finder](https://github.com/rachitgrg/NLP-research)

Our team built TinyReach to help blind and low-vision users find everyday objects indoors. Ask “Where is my bottle?” or “मेरी बोतल कहाँ है?” and the prototype combines speech recognition with a detector trained on 49 object categories. It estimates direction and distance, then gives spoken guidance offline.

[Team repository](https://github.com/rachitgrg/NLP-research) · [My fork](https://github.com/AqdamSuleman/NLP-research)

### [Deploying and monitoring an online bookstore](https://github.com/AqdamSuleman/SSED-ESE-Set-A/tree/main/evidence)

I containerized a supplied bookstore app and deployed it on Minikube with persistent PostgreSQL storage. I verified all five pods were ready and placed a test order.

Then I used Prometheus and a four-panel Grafana dashboard to track the service. I tested an alert for HTTP 5xx errors above 5% for two minutes and captured the full cycle from **Pending → Firing → Normal**.

[Deployment evidence](https://github.com/AqdamSuleman/SSED-ESE-Set-A/tree/main/evidence) · [Grafana dashboard JSON](https://github.com/AqdamSuleman/SSED-ESE-Set-A/blob/main/grafana/export.json) · [Pull request](https://github.com/atindeRR/SSED-ESE-Set-A/pull/77)

## Machine learning projects

| Project | What I built |
| --- | --- |
| [Byte pair encoding from scratch](https://github.com/AqdamSuleman/bpe-tokenizer/tree/main/bpe-tokenizer) | A pure Python tokenizer that counts adjacent symbols and merges the most frequent pair. The walkthrough traces how `low`, `lower` and `lowest` share subwords. |
| [Brain MRI classification](https://github.com/AqdamSuleman/Mohd_Suleman_Aqdam_brain_tumor_detection/blob/main/202401100300156_Mohd_Suleman_Aqdam.ipynb) | A TensorFlow notebook for binary image classification. I used convolutional layers, batch normalization and dropout to explore how a CNN learns from labelled MRI scans. |

## Tools I use

- **Machine learning** · Python, TensorFlow, Keras, scikit-learn, pandas
- **Web development** · JavaScript, React, Node.js, Express, MongoDB
- **Deployment and monitoring** · Docker, Kubernetes, PostgreSQL, Prometheus, Grafana
- **Algorithms** · C++, Java
