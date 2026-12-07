# Spam Email Classifier

A simple browser-based machine learning project that classifies email text as **Spam** or **Not Spam** using a **Multinomial Naive Bayes** model.

## Files

- `index.html` – application structure
- `style.css` – page design and responsive styling
- `script.js` – sample training data, Naive Bayes training, and prediction logic

## Run locally

1. Download all three project files.
2. Keep `index.html`, `style.css`, and `script.js` in the same folder.
3. Open `index.html` in a web browser.

No server, Python installation, or external library is required.

## Host on GitHub Pages

1. Create a new GitHub repository, for example `spam-email-classifier`.
2. Upload `index.html`, `style.css`, `script.js`, and `README.md` to the repository root.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, select **Deploy from a branch**.
5. Select the `main` branch and `/ (root)` folder, then save.
6. Wait for GitHub Pages to publish the site. Open the URL shown in the Pages section.

## How the model works

1. The app uses labeled example messages (`spam` and `ham`) as training data.
2. It tokenizes text into lowercase words.
3. It calculates class priors and word likelihoods.
4. Laplace smoothing helps handle words that were not present in the training examples.
5. The class with the higher log-probability is returned as the prediction.

## Important note

This is a learning/demo model trained on a small built-in sample dataset. Its confidence score is a model score, not a guarantee that an email is spam. For practical email filtering, train and test with a much larger, diverse, labeled dataset and evaluate precision, recall, F1-score, and false-positive rate. Do not use this demo as the sole basis for blocking important emails.
