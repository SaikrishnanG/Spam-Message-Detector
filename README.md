# Spam Message Detector

Classifies SMS messages as spam or not spam using TF-IDF features.

## Dataset
[SMS Spam Collection](https://archive.ics.uci.edu/dataset/228/sms+spam+collection) (Almeida & Hidalgo, UCI Machine Learning Repository, CC BY 4.0), downloaded from [this mirror](https://github.com/justmarkham/pycon-2016-tutorial). 5,574 messages; exact duplicates after cleaning are removed before an 80/20 stratified split.

## Run
    pip install -r requirements.txt
    jupyter notebook spam_detector.ipynb

## Metrics (test set, spam class)
| Model | Precision | Recall | F1 | Accuracy | CV F1 (train) |
|---|---|---|---|---|---|
| Always "ham" (baseline) | 0.000 | 0.000 | 0.000 | 0.877 | – |
| Multinomial Naive Bayes | 1.000 | 0.611 | 0.759 | 0.952 | 0.733 |
| Logistic Regression | 0.977 | 0.675 | 0.798 | 0.958 | 0.823 |
| Logistic Regression (balanced) | 0.929 | 0.937 | 0.933 | 0.983 | 0.911 |

The final model is **Logistic Regression with balanced class weights**, chosen by cross-validation on the training data. The vectorizer is fitted on training data only.

## Why accuracy alone is misleading
About 88% of messages are ham, so always answering "ham" gives about 88% accuracy while catching no spam. Naive Bayes has about 95% accuracy but misses roughly 4 in 10 spam messages.

## Error examples

| # | Message (shortened) | True → predicted | P(spam) | Why |
|---|---|---|---|---|
| 1 | “Hello darling how are you today? I would love to have a chat…” | spam → ham | 0.08 | Written like a personal message. *what, me, you, how* pull toward ham, and there is no price, number or prize. |
| 2 | “Have you been practising your curtsey?” | ham → spam | 0.65 | *your* and *been* are weighted toward spam. The unusual words *practising* and *curtsey* are not in the training vocabulary, so only common words are left. |
| 3 | “Hi, Mobile no. &lt;#&gt; has added you in their contact list on www.fullonsms.com…” | ham → spam | 0.90 | *com, free, www, mobile* look like advertising. It reads like a service advert, so the dataset label itself is debatable. |
| 4 | “Are you free now?can i call now?” | ham → spam | 0.92 | *call, free, now* are strong spam words. A bag of words cannot tell “are you free” (available) from “free prize”. |
| 5 | “Oh my god! I've found your number again! … text me back…” | spam → ham | 0.15 | Chatty wording (*me, my, im, oh*) outweighs *text* and the price. |

## Limitations
The data is old, so newer scams are poorly covered: the invented message "Your parcel is on hold. Pay the small redelivery fee..." is classified as not spam. Near-duplicate templates may make test scores optimistic.
