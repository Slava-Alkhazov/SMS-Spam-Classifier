# SMS Spam Classifier

A small machine learning project that uses TF-IDF and logistic regression to classify English SMS messages as spam or ordinary messages (`ham`).

## Data preparation

The [notebook](sms_spam_classifier.ipynb) loads the dataset, removes duplicate messages after normalizing case and whitespace, and summarizes the label distribution. Of the 5,574 original messages, 5,159 are unique. The unique messages include 4,517 ordinary messages and 642 spam messages.

## Run locally

Use Python 3.11 or newer. Open a terminal in the project folder. If you use Anaconda on Windows, open Anaconda Prompt.

```bash
python -m pip install -r requirements.txt
python -m jupyterlab
```

Open `sms_spam_classifier.ipynb` and select **Run → Run All Cells**.

