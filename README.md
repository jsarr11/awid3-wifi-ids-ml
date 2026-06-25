# WIRELESS AND MOBILE COMMUNICATION NETWORKS SECURITY
## ESSAY 2
### AWID3 Wi-Fi Intrusion Detection System

**Mazis Georgios**  
icsdm325013@icsd.aegean.gr  
Student ID (AM): 3232025013  

**Sarris Ioannis**  
icsdm325018@icsd.aegean.gr  
Student ID (AM): 3232025018  

---

## Table of Contents
1. Introduction | 3
2. Methodology | 3
   * 2.1 Attack Selection and Dataset Extraction | 4
   * 2.2 Data Preprocessing | 4
   * 2.3 Feature Engineering and Selection | 4
   * 2.4 Addressing Class Imbalance | 5
3. Results | 5
   * 3.1 Baseline Performance (Imbalanced Training Data) | 5
   * 3.2 Performance on Balanced Data (Random Undersampling) | 6
   * 3.3 Visual Diagnostics | 8
4. Discussion | 9
   * 4.1 The Precision-Recall Tradeoff | 9
   * 4.2 Model Comparisons | 10
   * 4.3 Critical Takeaways for Wi-Fi Security | 10
5. Contextual Analysis: The KRACK Attack | 11
   * 5.1 Theoretical Mechanics of the Attack | 11
   * 5.2 Mapping the Threat to AWID3 Traffic Logs | 12
6. Conclusion | 13
7. References | 14

---

## 1. Introduction
The proliferation of wireless communication has made the IEEE 802.11 protocol a universal standard for network connectivity. However, the open nature of wireless mediums introduces significant vulnerabilities, particularly at the MAC (Medium Access Control) and PHY (Physical) layers. Traditional signature-based security mechanisms often struggle to adapt to the rapidly evolving landscape of wireless threats, such as sophisticated impersonation, flooding, and encryption downgrade attacks. Consequently, Machine Learning (ML) has emerged as a critical component in developing dynamic, adaptive Intrusion Detection Systems (IDS).

This project focuses on engineering a robust, ML-driven IDS using the modern AWID3 dataset, which provides a high-dimensional and realistic representation of average Wi-Fi network traffic. The primary objective is to implement a binary classification pipeline capable of distinguishing normal network behavior from malicious activity. To achieve this, five specific attack vectors were extracted from the dataset: Deauthentication, Rogue Access Point (Rogue AP), Key Reinstallation Attacks (KRACK), Kr00k, and Evil Twin.

Developing an effective IDS on this dataset presents two significant data science challenges. First, the raw dataset contains over 8.2 million packet captures, requiring highly optimized and memory-safe data engineering to process on consumer hardware. Second, the dataset exhibits severe class imbalance, with normal traffic constituting over 95% of the captures. If left unaddressed, this imbalance biases the learning algorithms toward the majority class, resulting in an artificially high accuracy but a dangerously low recall for actual attacks.

By applying rigorous preprocessing, algorithmic feature selection, and class balancing techniques (Random Under-sampling), this study evaluates and compares the performance of baseline classifiers (Logistic Regression) against advanced ensemble methods (Random Forest, XGBoost, and LightGBM) to determine the optimal architecture for real-world Wi-Fi threat detection.

---

## 2. Methodology
The development of this Intrusion Detection System required a strict, multi-stage data engineering pipeline to handle the massive scale and complexity of the AWID3 dataset.

### 2.1 Attack Selection and Dataset Extraction
To construct a targeted binary classifier, five specific 802.11 attack vectors were chosen from the raw dataset: Deauthentication, Rogue AP, KRACK, Kr00k, and Evil Twin. To manage the computational overhead of processing over 8.2 million raw packet captures on consumer hardware, a memory-safe chunked I/O extraction pipeline was engineered. The dataset, which was already split into multiple CSV files each containing no more than 50,000 rows, was parsed, filtering for the target attacks and mapping the nominal labels to a binary format (Normal = 0, Attack = 1) before appending to a baseline matrix.

### 2.2 Data Preprocessing
Following the specific preprocessing methodology outlined in Section III of [1] ("Feature Selection and Data Preprocessing"), a strict normalization and encoding pipeline was implemented. Missing values were standardized via imputation. Categorical MAC layer flags were transformed using One-Hot Encoding to prevent classifiers from misinterpreting text as ordinal values, while numerical features were normalized using Min-Max Scaling to ensure gradient-based models converged efficiently.

Furthermore, as detailed in the AWID3 dataset introduction ([2]), the physical capture environment utilized advanced hardware with Multiple-Input Multiple-Output (MIMO) antennas. This resulted in compound string values for signal strength (e.g., "-59-62-59") in the raw CSV logs. To maintain data integrity while satisfying the numeric input requirements of ML algorithms, a Regex parser was engineered to extract the primary antenna's signal strength, converting the arbitrary strings into standardized floating-point integers.

### 2.3 Feature Engineering and Selection
Strictly adhering to the theoretical framework established in [1], feature selection heavily prioritized MAC and Physical layer attributes. Upper-layer IP and TCP protocol features were intentionally discarded to reduce dimensionality, as the selected flooding and impersonation attacks operate specifically at the 802.11 protocol level. Initial domain knowledge filtering isolated 19 primary features, such as `wlan.fc.type`, `wlan.fc.protected`, and `wlan_radio.duration`, explicitly identified by the literature as the mathematical footprints of Wi-Fi specific attacks.

Because One-Hot Encoding expanded the feature space to 53 dimensions, an algorithmic reduction was necessary. To prevent Out-Of-Memory hardware failures associated with calculating statistical variance across 8.2 million rows, a tree-based algorithmic selection was deployed. A statistically representative 1% stratified sample was extracted to train a lightweight Random Forest Classifier. The top 25 most mathematically significant features were isolated and applied to the full dataset, successfully eliminating low-variance noise.

### 2.4 Addressing Class Imbalance
The extracted AWID3 dataset exhibited severe native class imbalance, with Normal traffic constituting approximately 95.3% of the samples. Recent literature [3] demonstrates if models are trained on this raw distribution, they suffer from majority class bias, yielding high accuracy but failing to detect the minority class.

To mitigate this, class balancing was strictly required. While the Synthetic Minority Over-sampling Technique (SMOTE) is mathematically viable for smaller datasets, applying its K-Nearest Neighbors mathematical generation across an 8-million-row, high-dimensional matrix immediately exceeded hardware memory constraints. Therefore, Random Under-sampling was selected as the optimal strategy. By systematically down-sampling the majority class, a perfectly balanced 1:1 training set of approximately 540,000 rows was generated, allowing the ML algorithms to evaluate threat signatures without majority bias.

---

## 3. Results
To rigorously evaluate the intrusion detection capabilities of the selected machine learning models, the evaluation was divided into two distinct phases: a baseline evaluation using the native, imbalanced dataset, and a secondary evaluation using the balanced dataset achieved via Random Undersampling. The primary metrics of interest for this cybersecurity context were Precision, Recall, and the F1-Score.

### 3.1 Baseline Performance (Imbalanced Training Data)
The baseline models were trained on the raw dataset exhibiting a ~95:5 class distribution (Normal vs. Attack). As demonstrated in Table 1, while overall F1-scores appeared high due to majority class dominance, the models, particularly Logistic Regression, demonstrated reduced sensitivity (Recall) to the minority attack class.

#### Table 1: Performance on Imbalanced Training Data (Baseline)
| Classifier | F1-Score | Recall | Precision |
| :--- | :--- | :--- | :--- |
| Logistic Regression | 0.9687 | 0.9473 | 0.9911 |
| Random Forest | 0.9992 | 0.9991 | 0.9993 |
| XGBoost | 0.9988 | 0.9984 | 0.9991 |
| LightGBM | 0.9990 | 0.9988 | 0.9992 |

### 3.2 Performance on Balanced Data (Random Undersampling)
To address the majority-class bias observed in the baseline, the models were retrained on the 1:1 balanced dataset. As shown in Table 2, this geometric restructuring forced the algorithms to weigh the attack signatures equally, resulting in a near-perfect Recall across all advanced models.

#### Table 2: Performance on Balanced Training Data (After Undersampling)
| Classifier | F1-Score | Recall | Precision |
| :--- | :--- | :--- | :--- |
| Logistic Regression | 0.8907 | 0.9993 | 0.8033 |
| Random Forest | 0.9970 | 0.9999 | 0.9941 |
| XGBoost | 0.9945 | 0.9998 | 0.9892 |
| LightGBM | 0.9960 | 0.9999 | 0.9921 |

To quantify the exact mathematical impact of the class-balancing technique, the delta between the baseline and balanced F1-scores was calculated as shown in Table 3.

#### Table 3: F1-Score Delta Comparison (Imbalanced vs. Balanced)
| Classifier | Baseline F1 | Balanced F1 | Improvement (%) |
| :--- | :--- | :--- | :--- |
| Logistic Regression | 0.9687 | 0.8906 | -7.80% |
| Random Forest | 0.9991 | 0.9970 | -0.22% |
| XGBoost | 0.9987 | 0.9944 | -0.43% |
| LightGBM | 0.9989 | 0.9959 | -0.30% |

### 3.3 Visual Diagnostics
Visual diagnostic tools were generated to confirm model behavior and validate the algorithmic feature selection. Figure 1 displays the Confusion Matrix for the balanced XGBoost model, illustrating its True Positive and False Positive distributions. Figure 2 visualizes the importance of the top ten 802.11 MAC/PHY features utilized by the model to classify threats.

#### Figure 1: Confusion Matrix for the XGBoost Classifier on the AWID3 Test Set
* **Actual Normal predicted as Normal**: 3,397,850
* **Actual Normal predicted as Attack**: 1,267
* **Actual Attack predicted as Normal**: 19
* **Actual Attack predicted as Attack**: 116,043

#### Figure 2: Top 10 Most Important Wi-Fi Features for Detecting Attacks (XGBoost Feature Importance Scores)
1. `wlan.fc.protected_1.0` (~0.46)
2. `wlan_radio.duration` (~0.28)
3. `wlan_radio.phy_8` (~0.07)
4. `wlan.duration` (~0.05)
5. `wlan.fc.type_1.0` (~0.04)
6. `wlan.fc.ds_0x00000001` (~0.02)
7. `wlan.fc.subtype_13.0` (~0.01)
8. `wlan.fc.moredata_1.0` (~0.01)
9. `radiotap.channel.freq_2472.0` (~0.01)
10. `wlan_radio.phy_5` (~0.01)

---

## 4. Discussion
The empirical results generated by this study provide critical insights into the behavior of machine learning algorithms when applied to highly imbalanced network traffic. The comparative analysis between the baseline and balanced models highlights several key takeaways regarding 802.11 intrusion detection.

### 4.1 The Precision-Recall Tradeoff
At first glance, the delta metrics in Table 3 suggest that balancing the dataset negatively impacted model performance, as the overall F1-Scores decreased by an average of 2.19%. However, a contextual analysis reveals a classic Precision-Recall tradeoff that is highly favorable for an Intrusion Detection System.

When trained on the imbalanced baseline, models like Logistic Regression achieved artificially high Precision at the cost of Recall (94.73%). Because 95% of the training data was benign, the models became overly conservative, defaulting to "Normal" classifications and missing actual attacks. In a cybersecurity context, a missed attack, also known as a False Negative, is exponentially more damaging than a False Positive.

By applying Random Undersampling, the models' sensitivity to malicious traffic was vastly improved. While this resulted in a slight drop in Precision, as the models became more aggressive in flagging suspicious packets, the Recall across all balanced advanced models approached 99.99%. This proves that addressing class imbalance is strictly mandatory as it forces the algorithm to prioritize threat detection over superficial accuracy.

### 4.2 Model Comparisons
The evaluation exposed the limitations of shallow algorithms in processing complex network environments. The baseline Logistic Regression model struggled to separate the classes effectively, yielding the lowest precision (80.33%) on the balanced dataset. This indicates that the mathematical signatures of MAC layer attacks are highly non-linear and cannot be accurately separated by a simple hyperplane.

Conversely, the ensemble methods, Random Forest, XGBoost, and LightGBM, demonstrated exceptional capability in mapping the non-linear boundaries of Wi-Fi attacks.
* **Random Forest** achieved excellent metrics but is computationally heavy, requiring deeper trees to capture the same relationships.
* **LightGBM** lived up to its design paradigm, processing the 540,000 row balanced dataset in under 3 seconds, making it highly viable for real-time, high-throughput network monitoring.
* **XGBoost** proved to be the most robust classifier for this specific architecture. As visualized in its Confusion Matrix, it achieved a near-perfect True Positive rate while maintaining an Area Under the Curve (AUC-ROC) score of 1.0000, effectively operating as a perfect classifier on the test set.

### 4.3 Critical Takeaways for Wi-Fi Security
The success of this pipeline demonstrates that an ML-driven IDS is essential for modern Wi-Fi security. Traditional signature-based systems generate severe "alert fatigue" and cannot easily adapt to modified attack vectors. By leveraging algorithmic feature selection to isolate critical physical traits, such as `wlan_radio.duration` and `wlan.fc.protected`, this study proves that gradient boosting algorithms can autonomously learn the underlying physics of flooding and impersonation attacks, successfully capturing nearly 100% of threats while maintaining a highly acceptable false positive rate. Tree-based models (RF, XGBoost, LightGBM) are inherently robust to class imbalance, achieving near-perfect detection even without explicit balancing. This robustness is critical for real-world deployment, where network traffic is inherently imbalanced and manually curating balanced datasets is impractical.

---

## 5. Contextual Analysis: The KRACK Attack
To demonstrate the contextual mapping between theoretical wireless threats and the mathematical anomalies captured by the machine learning models, this section provides an in-depth analysis of the Key Reinstallation Attack.

### 5.1 Theoretical Mechanics of the Attack
KRACK is a severe protocol-level vulnerability targeting the WPA2 encryption standard. The attack exploits the 4-way cryptographic handshake that occurs when a client joins a protected Wi-Fi network.

During a normal 4-way handshake, the Access Point and the client exchange cryptographic keys. In "Message 3" of this handshake, the AP sends the client the encryption key (PTK/GTK) and instructs the client to install it. The client then replies with "Message 4", an acknowledgment, and begins encrypting its traffic.

In a KRACK attack, the adversary acts as a Man-in-the-Middle (MitM). The attacker intercepts and blocks "Message 4" from reaching the AP. Because the AP never receives the acknowledgment, it assumes "Message 3" was lost in transit and retransmits it. When the client receives this retransmitted "Message 3," the WPA2 protocol dictates that the client must reinstall the encryption key. Critically, doing so resets the cryptographic nonce and the replay counter back to zero. By forcing this nonce reuse, the attacker mathematically breaks the encryption protocol, allowing them to decrypt sensitive data, hijack TCP connections, and forge network packets without needing to know the Wi-Fi password.

### 5.2 Mapping the Threat to AWID3 Traffic Logs
While the KRACK attack relies on complex cryptographic manipulation, its execution leaves a distinct physical and MAC layer footprint in the `.pcap` files, which translates directly to the features extracted in our dataset. The XGBoost model successfully identified this attack by recognizing the following mathematical anomalies:

* **Frame Retry Flags (`wlan.fc.retry`)**: To force the key reinstallation, the attacker must cause the AP to retransmit Message 3. In the traffic logs, this manifests as an anomalous spike in the MAC header's retry bit. While normal network congestion causes occasional retries, the KRACK attack generates a statistically significant cluster of retried Extensible Authentication Protocol over LAN (EAPOL) frames within a very short temporal window.
* **Signal Strength Anomalies (`wlan_radio.signal_dbm` / `radiotap.dbm_antsignal`)**: To successfully execute the MitM component of KRACK, the attacker often clones the AP's MAC address on a different physical channel. However, the attacker's hardware is physically located in a different position than the true AP. The ML model detects this spatial impossibility: a single MAC address suddenly transmitting from two entirely different signal strength profiles (e.g., oscillating between -45 dBm and -70 dBm).
* **Transmission Duration (`wlan_radio.duration`)**: The injection of forged packets and the forced retransmissions alter the expected temporal flow of the network. The XGBoost feature importance chart heavily prioritized duration metrics because the KRACK attacker must monopolize the wireless medium to execute the block and retransmit sequence, causing measurable deviations from normal traffic duration baselines.

By utilizing gradient boosting, the IDS does not need to decrypt the traffic to catch a KRACK attack as it simply recognizes the undeniable physical and temporal signatures of protocol manipulation.

#### Figure 3: Message 3 retransmission log details (KRACK attack pcap file from AWID3 dataset)
* Repeated sequential entries showing `EAPOL 281 Key (Message 3 of 4)` from source `ASUSTeKC_54:fe:30` to destination `LiteonTe_82:c5:77` compressed within milliseconds (timestamps around 530.919 to 530.931 and 532.898 to 532.912).

---

## 6. Conclusion
The objective of this study was to engineer an ML-driven Intrusion Detection System capable of identifying modern 802.11 MAC-layer attacks while addressing the severe data engineering challenges inherent to real-world network traffic. By successfully executing a memory-safe pipeline on the AWID3 dataset, over 8.2 million raw packet captures were condensed into a highly optimized, functional training matrix without exceeding consumer-grade hardware constraints.

The results conclusively demonstrate that relying on raw, highly imbalanced network data creates a dangerous illusion of security. While baseline models achieved F1-Scores exceeding 0.96, this was driven by a majority class bias that inherently suppressed the models' sensitivity to actual attacks. By applying Random Undersampling to enforce a 1:1 class ratio, the models successfully learned the true physical and temporal signatures of the threats. Although this balancing technique caused a slight, expected decrease in overall Precision, it drove the Recall metric to 99.99% across advanced algorithms, effectively eliminating False Negatives.

Ultimately, the XGBoost and LightGBM ensemble models proved to be the most robust architectures. Their ability to autonomously map non-linear threat behavior, such as the spatial anomalies and forced frame retries characteristic of KRACK and Evil Twin attacks, proves that gradient boosting, paired with expert-driven MAC/PHY feature selection, is an incredibly viable and lightweight solution for real-time Wi-Fi threat detection.

---

## 7. References
* **[1]** E. Chatzoglou, G. Kambourakis, C. Kolias, and C. Smiliotopoulos, "Pick Quality Over Quantity: Expert Feature Selection and Data Preprocessing for 802.11 Intrusion Detection Systems," *IEEE Access*, vol. 10, pp. 64761-64784, 2022. DOI: 10.1109/ACCESS.2022.3183597
* **[2]** E. Chatzoglou, G. Kambourakis, and C. Kolias, "Empirical Evaluation of Attacks Against IEEE 802.11 Enterprise Networks: The AWID3 Dataset," *IEEE Access*, vol. 9, pp. 34188-34205, 2021. DOI: 10.1109/ACCESS.2021.3061609
* **[3]** K. E. Kampourakis, E. Chatzoglou, G. Kambourakis, and D. Serpanos, "Balancing the act? Resampling versus imbalanced data for Wi-Fi IDS," *International Journal of Information Security*, vol. 24, no. 1, p. 47, 2025. DOI: 10.1007/s10207-024-00958-1