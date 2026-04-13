# House Prices - Advanced Regression Techniques

## რა არის ეს პროექტი

Kaggle-ის კონკურსი სახლების ფასის პროგნოზირებაზე. 79 ფიჩერია სახლების შესახებ და ამის მიხედვით ფასს ვწინასწარმეტყველებთ. Train-ში 1460 ჩანაწერი, test-ში 1459.

## მიდგომა

ჯერ მონაცემები გავწმინდე, მერე ახალი ფიჩერები შევქმენი, feature selection სამი მეთოდით და ბოლოს რამდენიმე მოდელი გავტესტე. ყველაფერი MLflow-ზე დავლოგე dagshub-ით.

## ფაილები

- model_experiment.ipynb - ძირითადი notebook სადაც cleaning, feature engineering, selection და training არის
- model_inference.ipynb - registry-დან მოდელის ჩატვირთვა და test-ზე პრედიქტი
- data/train.csv, data/test.csv - kaggle მონაცემები
- README.md

## Feature Engineering

### NaN-ები

ბევრ ფიჩერში NaN იმას ნიშნავს რომ ის თვისება არ აქვს სახლს, მაგ PoolQC, Fence, GarageType ესენი None-ით შევავსე. რიცხვითებში 0 ჩავსვი. LotFrontage-ში Neighborhood-ის მიხედვით median ჩავსვი. დანარჩენი კატეგორიულები mode-ით რიცხვითები median-ით.

### კატეგორიული ცვლადები

ხარისხობრივ ფიჩერებს ordinal encoding გავუკეთე, მაგ ExterQual, KitchenQual ესენი Po=1 Fa=2 TA=3 Gd=4 Ex=5. დანარჩენ კატეგორიულებს one-hot encoding drop_first=True.

### ახალი ფიჩერები

TotalSF - ჯამური ფართობი, TotalBath - ჯამში აბაზანები, TotalPorchSF - ვერანდების ჯამი, HouseAge და RemodAge - სახლის ასაკი, HasPool HasGarage HasBsmt - binary ფლაგები.

skewness box-cox-ით გავასწორე სადაც skew > 0.75 იყო, 39 ფიჩერზე.

## Cleaning

2 outlier წავშალე რომლებსაც GrLivArea 4000-ზე მეტი ჰქონდათ მაგრამ ფასი 300k-ზე ნაკლები. SalePrice-ს log ტრანსფორმაცია გავუკეთე რადგან ძალიან skewed იყო.

## Feature Selection

სამი მეთოდი:
- Correlation - 50 ფიჩერი შეარჩია
- Mutual Information - 59 ფიჩერი
- Lasso - 125 ფიჩერი

robust set გავაკეთე მინიმუმ 2 მეთოდი რომ ეთანხმებოდა, 58 ფიჩერი გამოვიდა. 36 ფიჩერზე სამივე დაეთანხმა.

## Training

### მოდელები

7 მოდელი გავტესტე baseline-ად:
- Linear Regression - RMSE 0.189 ცუდი იყო
- Ridge - 0.113
- Lasso - 0.114
- ElasticNet - 0.113
- Random Forest - 0.136 overfit-ის ნიშნებით
- Gradient Boosting - 0.123
- XGBoost - 0.121

მერე ტოპ 3 სხვადასხვა feature set-ებით გავტესტე. all_features და lasso_features კარგად მუშაობდა.

### Hyperparameter Tuning

Ridge - GridSearchCV, alpha=10.0 გამოვიდა საუკეთესო
Gradient Boosting - RandomizedSearchCV, subsample=0.7 n_estimators=500 max_depth=4 lr=0.01
XGBoost - RandomizedSearchCV, subsample=0.7 reg_lambda=2.0 n_estimators=300 max_depth=3 lr=0.03

### Overfitting/Underfitting

- Overfit: Random Forest max_depth არ შევზღუდე, train RMSE 0.049 მაგრამ CV 0.136. ხე data-ს იმახსოვრებს
- Underfit: Linear Regression 5 ფიჩერით, CV RMSE 0.163. ცოტა ინფორმაცია აქვს
- Good fit: XGBoost რეგულარიზაციით, CV RMSE 0.125

### საბოლოო მოდელი

XGBoost ავირჩიე, ყველაზე დაბალი RMSE და overfitting კონტროლდება რეგულარიზაციით.

## MLflow

ლინკი: https://dagshub.com/zberi23/ML_davaleba_1.mlflow

ჩაწერილი მეტრიკები: cv_rmse_mean, cv_rmse_std, cv_r2_mean, train_rmse, overfit_ratio

### შედეგები
- მოდელი: XGBoost tuned, Model Registry-ში
- CV RMSE: 0.12225
- R²: 0.9060
- Kaggle: 0.13318
- 58 ფიჩერი robust set-იდან

## გაშვება

```
pip install pandas numpy scikit-learn xgboost mlflow dagshub scipy matplotlib seaborn
```

kaggle-დან train.csv და test.csv data/ ფოლდერში, მერე experiment notebook გაუშვით და ბოლოს inference.
