# Next-Basket Recommendation and Cancellation Risk for Online Retail

This project uses two years of online shop transactions to answer three questions:

1. **What type of product is a customer likely to buy next?**
2. **How much is their next basket likely to be worth?**
3. **Is the customer likely to cancel an order in the next 60 days?**

The work follows the CRISP-DM framework, from business understanding to evaluation. The full analysis, with saved results, is in [`Deep_Learning_Online_Retail.ipynb`](Deep_Learning_Online_Retail.ipynb).

## Data

[Online Retail II](https://archive.ics.uci.edu/dataset/502/online+retail+ii) from the UCI Machine Learning Repository, covering December 2009 to December 2011.

| | Count |
| --- | ---: |
| Raw transaction rows | 1,067,371 |
| Rows after cleaning | 779,415 |
| Customers | 5,878 |
| Completed invoices | 36,959 |
| Products | 4,629 |

Most of the removed rows had no customer ID. Cancelled orders were kept separately and used as customer history.

## Method

- **Product groups:** 24 groups based on product descriptions (Sentence-BERT embeddings) and 13 groups based on which products are bought together.
- **Features:** seasonality, basket value, previous basket and past cancellations.
- **Split:** by date, with the earliest 70% of baskets for training, the next 15% for validation and the latest 15% for testing. Feature selection, encoding and scaling use the training period only.
- **Models:** LSTM, GRU and a feed-forward neural network (ANN), compared with Random Forest and XGBoost for the classification tasks.

## Results on the test period

### Recommendation

Hit@3 is the share of cases where the correct group is among the model's top three suggestions.

| Target | Best model | Hit@3 | Macro F1 |
| --- | --- | ---: | ---: |
| Product group by buying behaviour (13 groups) | LSTM | 0.609 | 0.213 |
| Price tier | LSTM | 0.533 | 0.203 |
| Product group by description (24 groups) | XGBoost | 0.460 | 0.163 |

### Cancellation risk

| Best model | ROC-AUC | Average precision | Balanced accuracy | Share of positive cases |
| --- | ---: | ---: | ---: | ---: |
| XGBoost | 0.763 | 0.693 | 0.693 | 0.348 |

### Basket value

Basket value was hard to predict. The model with the lowest average error (ANN) was off by 332.83 on average and had an R² of only 0.05, so it is not accurate enough to use.

## Limitations

- The models predict a product **group**, not an exact product.
- Macro F1 is low, which means that less common groups are predicted poorly.
- The results are not yet compared with a simple rule, such as always suggesting the three most popular groups.
- The product groups were built from the full dataset before the split, so they contain some information from the test period.
- The ANN was unstable on some of the value targets.

## Next steps

- Add a most-popular-groups baseline.
- Build the product groups from the training period only.
- Calibrate the cancellation probabilities.

## Run it

1. Download `online_retail_II.xlsx` from the UCI page and put it in this folder.
2. Install the packages and open the notebook:

```bash
pip install -r requirements.txt
jupyter lab Deep_Learning_Online_Retail.ipynb
```

## Author

Tanvir Rubayet Khandaker, MSc Data and Business Analytics, Rennes School of Business
