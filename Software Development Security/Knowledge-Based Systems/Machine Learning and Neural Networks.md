**Machine learning (ML)** lets a system **learn patterns from data** and improve with experience, instead of being given explicit rules by a human (contrast [[Expert Systems]]). It is the basis of most current artificial intelligence, including fraud detection, anomaly detection, and generative models.

## Learning Approaches

| Approach | How it learns | Example |
|---|---|---|
| **Supervised** | From **labeled** examples (input and correct answer) | Classifying email as spam or not, from messages already marked |
| **Unsupervised** | Finds structure in **unlabeled** data, with no answers given | Clustering users to spot unusual behaviour (see [[Access Control Models]] for behavioural access control) |
| **Reinforcement** | Learns by trial and error from **rewards and penalties** | A system improving its strategy through repeated attempts |

## Neural Networks and Deep Learning

A **neural network** is a model loosely inspired by the brain: layers of connected nodes ("neurons"), each combining its inputs with a **weight** and passing a result onward. **Training** adjusts the weights until the output is accurate. **Deep learning** uses networks with many layers, which handle images, speech, and language well but need large amounts of data and computing power.

A key property: a trained network is largely a **black box**. It is hard to explain *why* it gave a particular answer, which makes it difficult to audit, hard to justify an automated decision to the person affected, and difficult to detect when it has quietly gone wrong.

## Security and Risk Concerns

- **Training data integrity** — a model is only as good as its data. **Data poisoning** corrupts the training set so the model learns the wrong thing or contains a hidden trigger. Control: protect and validate data sources, and treat the training pipeline as a critical asset.
- **Evasion (adversarial inputs)** — inputs crafted to fool a trained model, such as small changes that make a classifier misread an image or let malware pass a detector.
- **Model theft and inversion** — extracting the model itself, or recovering **private training data** from its outputs, which is a privacy breach (see [[Data Protection Methods]]).
- **Prompt injection** in language-model applications — hostile text in the input that overrides the instructions the system was given (an input validation failure, see [[Software Assurance and Failure Handling]]).
- **Bias** — a model learns and amplifies the biases in its data, with legal and ethical consequences.
- **Overreliance and accountability** — automation does not transfer responsibility. A human remains accountable, and high-impact decisions need human oversight.
- **Supply chain** — pre-trained models and data are third-party components to be vetted like any others (see [[Third-Party Software and Service-Level Agreements]]).

Security teams also use ML defensively, for anomaly detection, malware classification, and behavioural analytics (see [[Security Monitoring and SIEM]]), where the tuning of false positives and false negatives matters.

## Key Points

- **Machine learning learns from data**; supervised uses labeled data, unsupervised finds structure in unlabeled data, reinforcement uses rewards.
- **Neural networks are weighted layers of nodes**; deep learning has many layers and is hard to explain.
- **The main risks are poisoned training data, adversarial inputs, privacy leakage, bias, and unexplainable decisions.**
- **Humans stay accountable** for what an automated system decides.
